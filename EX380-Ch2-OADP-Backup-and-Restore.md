# Chapter 2: Back Up and Restore Applications with OADP


> **Objectives covered (from the exam page)**
> Export and import a Kubernetes application | Export and import container images | Deploy the OADP operator | Configure a full application backup including data and resources | Configure and use volume snapshots | Schedule a recurring backup | Restore applications


## 2.1 How OADP works

- OADP (OpenShift API for Data Protection) packages Velero for OpenShift. You install it with the OADP Operator into the openshift-adp namespace.
- One DataProtectionApplication (DPA) resource configures everything: the Velero plugins, the backup storage location (an S3-compatible bucket), and optionally the node agent used for file-system backups.
- A Backup resource captures Kubernetes objects (always) and volume data (by CSI snapshot, by file-system backup with the node agent, or both). A Restore resource recreates them. A Schedule resource creates Backups on a cron schedule.
- All of these are Velero custom resources in openshift-adp. Everything you do with them is declarative, which is what the persistence rule rewards.

| Volume data method | How it works | Needs | Use when |
|---|---|---|---|
| CSI snapshots | Takes a VolumeSnapshot of each PVC at backup time | A CSI driver with snapshot support, a VolumeSnapshotClass labelled for Velero, the csi plugin | Fast, storage-native; data stays on the storage array unless you move it |
| CSI snapshots with data mover | Snapshot, then copies the data to the object store (snapshotMoveData) | Node agent enabled, CSI plugin | You need the data off the primary storage system (real disaster recovery) |
| File-system backup (kopia) | The node agent reads the volume contents and uploads them | nodeAgent enabled with uploaderType kopia | No snapshot support, or storage-independent backups |


> *Version note: older OADP releases used Restic for file-system backups and a VolSync-based data mover. Current releases use Kopia and a built-in data mover, and the Velero field is defaultVolumesToFsBackup. Check the OADP documentation for the release on your exam cluster.*


```
oc get pods -n openshift-adp                 # controller-manager, velero, node-agent per node
oc get dpa -n openshift-adp                  # should show Reconciled
oc get backupstoragelocation -n openshift-adp   # PHASE must be Available
oc get backup,restore,schedule -n openshift-adp

# Velero CLI inside the cluster (handy for describe and logs)
alias velero='oc -n openshift-adp exec deployment/velero -c velero -it -- ./velero'
velero backup describe <name> --details ; velero backup logs <name>
```


## 2.2 Lab setup

You need an S3-compatible bucket and a small test application with data. MinIO inside the cluster is enough for practice.


```
# MinIO for the lab (emptyDir storage is fine for practice)
oc new-project minio
oc create deployment minio --image=quay.io/minio/minio -n minio -- \
   minio server /data --console-address :9001
oc set env deployment/minio MINIO_ROOT_USER=minioadmin MINIO_ROOT_PASSWORD=minioadmin123 -n minio
oc expose deployment minio --port=9000 -n minio
# Create the bucket named oadp with the MinIO console, or with the mc client:
#   mc alias set lab http://minio.minio.svc:9000 minioadmin minioadmin123 ; mc mb lab/oadp

# Test application: a PVC and a pod that writes timestamps
oc new-project myapp
cat <<EOF | oc apply -n myapp -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data }
spec: { accessModes: [ReadWriteOnce], resources: { requests: { storage: 1Gi } } }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: data-writer }
spec:
  replicas: 1
  selector: { matchLabels: { app: data-writer } }
  template:
    metadata: { labels: { app: data-writer } }
    spec:
      containers:
      - name: writer
        image: registry.access.redhat.com/ubi9/ubi-minimal:latest
        command: ["sh", "-c", "date >> /data/stamp.txt; sleep infinity"]
        volumeMounts: [ { name: data, mountPath: /data } ]
      volumes: [ { name: data, persistentVolumeClaim: { claimName: data } } ]
EOF
oc exec -n myapp deploy/data-writer -- cat /data/stamp.txt     # note the line, you will verify it later
```


## 2.3 Deploy the OADP operator


### Procedure

- Install the OADP Operator from OperatorHub into openshift-adp (console), or apply a Namespace, OperatorGroup and Subscription.
- Create the credentials Secret from a file in the cloud-credentials format.
- Create the DataProtectionApplication, then check it reconciles and the backup storage location becomes Available.

```
oc get packagemanifest redhat-oadp-operator -n openshift-marketplace \
  -o jsonpath='{.status.channels[*].name}'        # confirm the channel name

apiVersion: v1
kind: Namespace
metadata: { name: openshift-adp }
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata: { name: oadp-operator-group, namespace: openshift-adp }
spec: { targetNamespaces: [openshift-adp] }
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata: { name: redhat-oadp-operator, namespace: openshift-adp }
spec:
  channel: stable
  installPlanApproval: Automatic
  name: redhat-oadp-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace

oc get csv -n openshift-adp                       # wait for Succeeded
```


```
# credentials-velero  (the file you load into the Secret)
[default]
aws_access_key_id=minioadmin
aws_secret_access_key=minioadmin123

oc create secret generic cloud-credentials -n openshift-adp --from-file cloud=credentials-velero

apiVersion: oadp.openshift.io/v1alpha1
kind: DataProtectionApplication
metadata: { name: dpa, namespace: openshift-adp }
spec:
  configuration:
    velero:
      defaultPlugins: [openshift, aws, csi]
    nodeAgent:
      enable: true
      uploaderType: kopia
  backupLocations:
  - name: default
    velero:
      provider: aws
      default: true
      credential: { name: cloud-credentials, key: cloud }
      objectStorage: { bucket: oadp, prefix: velero }
      config:
        region: us-east-1
        s3Url: http://minio.minio.svc:9000
        s3ForcePathStyle: "true"
        profile: default
```


### Traps

- The Secret key must be cloud and the file must use the [default] profile format. A wrong key name gives an Unavailable backup location with a credentials error.
- S3-compatible storage needs s3Url and s3ForcePathStyle: "true". HTTPS endpoints with a private CA need the CA (base64) in objectStorage.caCert.
- Plugins: include aws for any S3-compatible store, openshift for OpenShift resources, and csi when using CSI snapshots. Missing plugins cause silent gaps.
- File-system backups need nodeAgent.enable: true. Check that a node-agent pod runs on each node that hosts volumes.
- If the bucket does not exist the location stays Unavailable. Create it first.

## 2.4 Configure a full application backup (resources and data)

A full backup of an application means its namespace resources (Deployments, Services, Routes, ConfigMaps, Secrets, PVCs, ImageStreams) plus the data on its volumes. The Backup resource below does both with file-system backup.


```
apiVersion: velero.io/v1
kind: Backup
metadata: { name: myapp-backup, namespace: openshift-adp }
spec:
  includedNamespaces: [myapp]
  storageLocation: default
  ttl: 48h0m0s
  defaultVolumesToFsBackup: true      # back up every volume's data with kopia
  snapshotVolumes: false

oc apply -f backup.yaml
oc get backup myapp-backup -n openshift-adp -w          # Phase: New > InProgress > Completed
velero backup describe myapp-backup --details           # volumes backed up, warnings, errors
```

- If you do not want every volume backed up, leave defaultVolumesToFsBackup false and opt in per pod with the annotation backup.velero.io/backup-volumes: data.
- Cluster-scoped objects (such as a ClusterRole or SCC the app needs) are not included by default. Add includeClusterResources: true or name them in includedClusterScopedResources when the task requires it.
- For databases, quiesce with backup hooks: pre.hook.backup.velero.io/command and post.hook.backup.velero.io/command annotations on the pod, so the data is consistent.
- ttl controls retention. The default is 720 hours (30 days); expired backups and their stored data are removed automatically.

> *A Completed phase is the goal. PartiallyFailed means some items failed: read the logs and fix, then back up again. Do not move on with a PartiallyFailed backup.*


## 2.5 Configure and use volume snapshots


### Procedure

- Confirm the storage class uses a CSI driver that supports snapshots and that a VolumeSnapshotClass exists (oc get volumesnapshotclass).
- Label the VolumeSnapshotClass for Velero and set its deletionPolicy to Retain, so snapshot content is not removed when the VolumeSnapshot object is deleted.
- Make sure the csi plugin is in the DPA, then back up with snapshots enabled.

```
oc get volumesnapshotclass
oc label volumesnapshotclass <class> velero.io/csi-volumesnapshot-class=true
oc patch volumesnapshotclass <class> --type merge -p '{"deletionPolicy":"Retain"}'

apiVersion: velero.io/v1
kind: Backup
metadata: { name: myapp-snap, namespace: openshift-adp }
spec:
  includedNamespaces: [myapp]
  storageLocation: default
  snapshotVolumes: true
  snapshotMoveData: false             # true copies snapshot data to the bucket (needs nodeAgent)
  ttl: 48h0m0s

oc get volumesnapshot -n myapp ; oc get volumesnapshotcontent     # snapshots were created
velero backup describe myapp-snap --details                        # CSI Snapshots section
```


### Traps

- No label on the VolumeSnapshotClass means Velero cannot choose a class and the volume is skipped. The backup can still show Completed with a warning, so read the describe output.
- Without snapshotMoveData the data stays on the storage array. If the array is lost, so is the backup. State clearly which one a task needs.
- Do not combine defaultVolumesToFsBackup and snapshots on the same volume unless the task asks: pick one data method per volume.

## 2.6 Schedule a recurring backup


```
apiVersion: velero.io/v1
kind: Schedule
metadata: { name: myapp-nightly, namespace: openshift-adp }
spec:
  schedule: "0 2 * * *"              # 02:00 every day (cron fields: min hour dom month dow)
  template:
    includedNamespaces: [myapp]
    storageLocation: default
    defaultVolumesToFsBackup: true
    ttl: 168h0m0s                    # keep 7 days

oc get schedule -n openshift-adp
oc get backup -n openshift-adp | grep myapp-nightly     # backups are named <schedule>-<timestamp>
oc patch schedule myapp-nightly -n openshift-adp --type merge -p '{"spec":{"paused":true}}'
```

- Test quickly: temporarily set schedule to "*/5 * * * *", wait for one backup to appear and complete, then set it back to the required schedule.
- Schedules are evaluated in the Velero server's time zone, normally UTC. If a task gives a local time, convert it.
- A Schedule is declarative, survives restarts and satisfies a task that asks for ongoing backups. A one-off Backup does not.

## 2.7 Restore applications


### Restore after a disaster


```
oc delete project myapp                                    # simulate the disaster
oc get project myapp                                       # wait until it is really gone

apiVersion: velero.io/v1
kind: Restore
metadata: { name: restore-myapp, namespace: openshift-adp }
spec:
  backupName: myapp-backup
  includedNamespaces: [myapp]
  restorePVs: true

oc apply -f restore.yaml
oc get restore restore-myapp -n openshift-adp -w           # Completed
oc get pods,pvc -n myapp
oc exec -n myapp deploy/data-writer -- cat /data/stamp.txt   # the original line must be there
```


### Restore into a different namespace or cluster


```
spec:
  backupName: myapp-backup
  namespaceMapping: { myapp: myapp-restored }
# New cluster: install OADP there with a DPA that points to the SAME bucket and prefix;
# the existing backups appear after the backup location syncs (a minute or so).
oc get backup -n openshift-adp
```


### Traps

- Restoring on top of an existing namespace only creates what is missing, and prints warnings for the rest. Delete the namespace first for a clean restore, and wait for the deletion to finish.
- File-system restores add an init container to the restored pods that waits for the data. If it hangs, check the node-agent pods and PodVolumeRestore objects.
- Pods that need privileged SCCs or fixed UIDs may fail after restore: check events and the namespace annotations.
- A restore marked PartiallyFailed needs velero restore logs &lt;name&gt;. Fix the cause and restore again under a new name.

## 2.8 Export and import a Kubernetes application

Besides OADP, the exam objective expects you to move an application's definition (and data) between namespaces or clusters with oc. The pattern: export YAML, strip cluster-assigned fields, apply it in the target, and copy the data.


```
# Export resources (Secrets and PVCs are included only when you ask for them)
oc get deploy,svc,route,cm,secret,pvc,hpa -n myapp -o json | jq '
  del(.items[].metadata.uid, .items[].metadata.resourceVersion,
      .items[].metadata.creationTimestamp, .items[].metadata.managedFields,
      .items[].metadata.ownerReferences, .items[].status,
      .items[].spec.clusterIP, .items[].spec.clusterIPs, .items[].spec.volumeName)
  | .items |= map(select(.type != "kubernetes.io/service-account-token"))
' > myapp-export.json

# Import into another namespace (or log in to the other cluster first)
oc new-project myapp-copy
sed 's/"namespace": "myapp"/"namespace": "myapp-copy"/' myapp-export.json | oc apply -f -

# Copy data in and out of a running pod
oc rsync -n myapp deploy/data-writer:/data ./data-backup/
oc rsync ./data-backup/ -n myapp-copy deploy/data-writer:/data
```

- Routes keep their host. When importing into the same cluster, change or remove spec.host to avoid a conflict.
- Remove auto-created objects (service-account token secrets, the default ServiceAccounts, build and deployer secrets) so the import does not fail.
- oc rsync needs tar in the container image. If the image lacks tar, copy through a helper pod that mounts the same PVC.

## 2.9 Export and import container images

Three common tools: oc image mirror (registry to registry), skopeo (copy between registries and archives), and oc import-image (bring an external image into an ImageStream). podman save and load work for tar files.


```
# Registry to registry
oc image mirror registry.example.com/team/app:1.0=quay.io/myorg/app:1.0
skopeo copy docker://registry.example.com/team/app:1.0 docker://quay.io/myorg/app:1.0 \
  --src-creds user:pass --dest-creds user:pass

# To and from an archive (for disconnected transfer)
skopeo copy docker://registry.example.com/team/app:1.0 oci-archive:app-1.0.tar
skopeo copy oci-archive:app-1.0.tar docker://registry.internal.example.com/team/app:1.0
podman save -o app.tar registry.example.com/team/app:1.0 ; podman load -i app.tar

# Into the internal registry
oc patch configs.imageregistry.operator.openshift.io/cluster --type merge -p '{"spec":{"defaultRoute":true}}'
HOST=$(oc get route default-route -n openshift-image-registry -o jsonpath='{.spec.host}')
podman login -u $(oc whoami) -p $(oc whoami -t) $HOST
skopeo copy docker://registry.example.com/team/app:1.0 docker://$HOST/myapp/app:1.0 \
  --dest-creds $(oc whoami):$(oc whoami -t)

# Or import by reference into an ImageStream
oc import-image app:1.0 --from=registry.example.com/team/app:1.0 --confirm -n myapp
oc get is,istag -n myapp
```

- Registries with a private CA need the CA trusted on the host (or --tls-verify=false for skopeo and --insecure for oc image mirror in a lab only).
- Use --all with skopeo copy for multi-architecture images, and --filter-by-os with oc image mirror when you need a single architecture.
- Pushing needs the right to edit the target project (the image-pusher role on the project). Pulling across projects needs system:image-puller.

## 2.10 Where to look in the documentation


| Task | Documentation area |
|---|---|
| Install OADP, DPA, credentials | Backup and restore book &gt; OADP application backup and restore &gt; Installing OADP |
| Backups, schedules, hooks, restores | OADP &gt; Backing up applications; Restoring applications |
| CSI snapshots and data mover | OADP &gt; Backing up applications using CSI snapshots and the data mover |
| Troubleshooting | OADP &gt; Troubleshooting (velero describe and logs, backup location status) |
| Images | Images book: Managing images, Using image streams, oc image mirror; Registry book for the default route |
| Command help | oc image mirror --help, oc rsync --help, skopeo copy --help |


## 2.11 Exam-style practice tasks


> *Target under 25 minutes per task using only the product docs. Do each from a clean state at least twice.*


| # | Task | Done when (verify like a grader) |
|---|---|---|
| 1 | Install OADP in openshift-adp and configure a DataProtectionApplication for the supplied S3 bucket and credentials | oc get dpa shows Reconciled; the backup storage location is Available; the Velero and node-agent pods are Running |
| 2 | Create a full backup of project myapp including PVC data, retained for 48 hours | Backup phase Completed with no errors; describe --details lists the volume as backed up; the TTL is 48h |
| 3 | Back up myapp using CSI snapshots instead, with the correct snapshot class | VolumeSnapshot and VolumeSnapshotContent objects exist; the VolumeSnapshotClass has the Velero label |
| 4 | Create a schedule that backs up myapp every day at 02:00 and keeps 7 days | oc get schedule shows it; a test run produced a Completed backup; the cron and ttl match the task |
| 5 | Delete project myapp and restore it from the latest backup, then restore a copy into myapp-restored | The app runs; the original data line is present; the copy namespace is separate |
| 6 | Export myapp to YAML and import it into myapp-copy; mirror image app:1.0 into the internal registry and tag it into an ImageStream | The copy runs and its route works; oc get istag shows app:1.0; the image digest matches the source |


## 2.12 Chapter 2 checklist and quick-fire questions

- I can install OADP from the CLI and console, and I know the Secret key name and credentials format.
- I can write a DPA for S3-compatible storage with the right plugins and enable the node agent.
- I can explain CSI snapshots, the data mover and file-system backup, and choose between them.
- I can write Backup, Schedule and Restore resources from memory and read describe and logs output.
- I can restore after deleting a namespace, and restore into a different namespace.
- I can export and import an application with oc and jq, move data with oc rsync, and move images with skopeo and oc image mirror.

| Question | Strong answer (outline) |
|---|---|
| The backup location stays Unavailable. What do you check? | The credentials Secret name and key (cloud), its content format, the bucket name, s3Url and path-style setting, region, TLS trust (caCert), and the Velero pod logs. |
| A backup finished PartiallyFailed. What next? | velero backup describe --details and logs to find the failing items (volumes without a snapshot class, missing plugins, hooks), fix the cause, and take a new backup. Never rely on a partial backup. |
| What is the difference between a CSI snapshot backup and a data mover backup? | A snapshot stays in the storage system and is fast but shares the storage's fate. The data mover also copies the snapshot's data into the object store, which survives loss of the primary storage. |
| The restore completed but the application has no data. Why? | Volumes were not backed up (no snapshot class label, fs backup not enabled, or the pod volume was not selected), or restorePVs was false. Check the original backup's volume section. |
| How do you keep backups of one cluster usable from another? | Point the second cluster's DPA at the same bucket and prefix, wait for the sync, then restore. Make sure plugins and storage classes exist on the target. |


[Previous: Chapter 1](EX380-Ch1-Authentication-and-Identities) | [Overview](EX380-Overview) | [Next: Chapter 3](EX380-Ch3-Cluster-Partitioning)
