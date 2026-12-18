# Chapter 1: Authentication and Identities


> **Objectives covered (from the exam page)**
> Integrate OpenShift with LDAP | Integrate with the Red Hat SSO OIDC (Keycloak) | Manage multiple identity providers | Configure authentication | Configure and synchronize OpenShift groups | Resolve synchronization conflicts | Maintain group synchronization on a schedule | Configure RBAC roles with users and groups | Create and use authentication tokens with kubeconfig files | Create and use authentication certificates with kubeconfig files


## 1.1 How OpenShift authentication works

- The built-in OAuth server (pods in openshift-authentication, managed by the authentication cluster operator) authenticates users and issues access tokens.
- You configure identity providers (IdPs) in the cluster-scoped OAuth resource named cluster, under spec.identityProviders. Secrets and ConfigMaps the IdP needs live in the openshift-config namespace.
- On first login the cluster creates a User and an Identity object (named &lt;idp-name&gt;:&lt;id&gt;). Group membership and RBAC bind to the User name, so the username mapping must be consistent with group sync.
- After you change the OAuth resource, the operator rolls out the OAuth pods. Wait until oc get co authentication shows Available=True, Progressing=False and Degraded=False before testing.

| mappingMethod | Behavior | Use when |
|---|---|---|
| claim (default) | Creates the user from the preferred username. Fails if that username is already mapped to a different identity | One authoritative IdP, or separate user populations per IdP |
| lookup | Does not create users; an admin must create User and Identity objects and the mapping | Tight control over who can log in |
| add | Adds the new identity to an existing user with the same username | Same person logs in through more than one IdP |
| generate | Creates a unique username when the preferred name is taken | Rarely, when collisions are expected |


```
oc get oauth cluster -o yaml              # current IdPs
oc get co authentication                  # operator health after a change
oc get pods -n openshift-authentication -w
oc logs -n openshift-authentication deploy/oauth-openshift --tail=50
oc get users ; oc get identity            # created at first login
```


## 1.2 Lab setup (do this once)

You need a directory and an OIDC provider to practise against. A small OpenLDAP container or VM and a Keycloak instance (the Red Hat build of Keycloak operator on the cluster, or upstream Keycloak in a VM) are enough.


```
# users.ldif (load with ldapadd; generate hashes with slappasswd)
dn: ou=people,dc=example,dc=com
objectClass: organizationalUnit
ou: people

dn: uid=alice,ou=people,dc=example,dc=com
objectClass: inetOrgPerson
uid: alice
cn: Alice Admin
sn: Admin
mail: alice@example.com
userPassword: {SSHA}<hash>

dn: ou=groups,dc=example,dc=com
objectClass: organizationalUnit
ou: groups

dn: cn=ocp-admins,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: ocp-admins
member: uid=alice,ou=people,dc=example,dc=com

# Create bob and carol and a developers group the same way
ldapsearch -x -H ldaps://ldap.example.com -D "uid=svc-ocp,ou=services,dc=example,dc=com" -W \
  -b "ou=people,dc=example,dc=com" "(uid=alice)"       # prove the bind works first
```


## 1.3 Integrate OpenShift with LDAP


### Procedure

- Create the bind-password secret and the CA ConfigMap in openshift-config. The secret key must be bindPassword and the ConfigMap key must be ca.crt.
- Add the LDAP entry to spec.identityProviders in the OAuth resource (edit it, or apply a complete manifest).
- Wait for the authentication operator, then log in as an LDAP user to prove it.

```
oc create secret generic ldap-bind --from-literal=bindPassword='<password>' -n openshift-config
oc create configmap ldap-ca --from-file=ca.crt=ldap-ca.crt -n openshift-config

apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: corp-ldap
    mappingMethod: claim
    type: LDAP
    ldap:
      url: ldaps://ldap.example.com/ou=people,dc=example,dc=com?uid
      bindDN: uid=svc-ocp,ou=services,dc=example,dc=com
      bindPassword: { name: ldap-bind }
      ca: { name: ldap-ca }
      insecure: false
      attributes:
        id: [dn]
        preferredUsername: [uid]
        name: [cn]
        email: [mail]
```


```
oc apply -f oauth.yaml        # or: oc edit oauth cluster
oc get co authentication -w   # wait for Progressing=False
oc login -u alice -p '<password>' https://api.<cluster>.<domain>:6443
oc whoami ; oc get identity
```


> *The URL format is ldaps://host[:port]/baseDN?attribute?scope?filter. The attribute after the question mark is the one matched against the login name. Use ldap:// with insecure: true only in a lab, never for the exam unless the task says so.*


### Traps

- Replacing the whole identityProviders list by accident and deleting an existing IdP. Always oc get oauth cluster -o yaml first, then edit.
- Wrong secret key name (it must be bindPassword) or wrong ConfigMap key (ca.crt). The operator shows the error in its conditions: oc describe co authentication.
- The preferredUsername attribute differs from the name used by the later group sync. They must match.
- Self-signed LDAP certificate not trusted because the CA ConfigMap is missing or has the wrong content.

## 1.4 Integrate OpenShift with Red Hat SSO (Keycloak) using OIDC

Red Hat's single sign-on product is now the Red Hat build of Keycloak. OpenShift connects to it with the OpenID Connect identity provider type.


### Procedure

- In Keycloak, create a realm (for example ocp) and a confidential client (for example openshift) with the standard flow enabled.
- Set the valid redirect URI to https://oauth-openshift.apps.&lt;cluster&gt;.&lt;domain&gt;/oauth2callback/&lt;idp-name&gt;. The last path segment must equal the IdP name in the OAuth resource.
- Copy the client secret from the Credentials tab. Add a Group Membership mapper (token claim name groups, full group path off) if the task wants Keycloak groups in OpenShift.
- Create the client-secret Secret (key clientSecret) and, if needed, the CA ConfigMap in openshift-config, then add the OpenID entry.

```
oc create secret generic keycloak-client --from-literal=clientSecret='<secret>' -n openshift-config
oc create configmap keycloak-ca --from-file=ca.crt=keycloak-ca.crt -n openshift-config

  - name: rhsso
    mappingMethod: claim
    type: OpenID
    openID:
      clientID: openshift
      clientSecret: { name: keycloak-client }
      ca: { name: keycloak-ca }
      issuer: https://keycloak.apps.example.com/realms/ocp
      claims:
        preferredUsername: [preferred_username]
        name: [name]
        email: [email]
        groups: [groups]
      extraScopes: [email, profile]
```


### Traps

- The issuer must be https, must match the realm URL exactly, and must not carry a query string or fragment. Older Red Hat SSO 7.x used a /auth/realms/ path, newer Keycloak builds use /realms/.
- A redirect URI that does not match the IdP name gives an invalid redirect error at login.
- Keycloak users with no preferred_username claim cannot log in. Check the client scopes and the user profile.
- Groups arriving from the token claim are managed on login and can clash with LDAP-synced groups of the same name (see 1.7).

## 1.5 Manage multiple identity providers

Add each IdP as another list entry with a unique name. The name prefixes every identity (corp-ldap:alice, rhsso:alice) and appears on the login page as a choice.


```
spec:
  identityProviders:
  - name: corp-ldap          # first IdP (unchanged)
    ...
  - name: rhsso              # second IdP appended to the list
    ...

# Inspect and clean up
oc get identity
oc delete identity rhsso:alice ; oc delete user alice     # after removing an IdP or fixing a mapping
```


| Situation | What happens | Fix |
|---|---|---|
| Different people, different IdPs, no name overlap | Works with claim | Nothing |
| Same username from both IdPs, same person | Second login fails with claim: user is already mapped to another identity | Use mappingMethod: add on the IdP that should attach to the existing user, only if both IdPs are authoritative |
| Same username, different people | Same failure, and add would merge two people | Map a unique attribute (for example email) as preferredUsername, or use different claims per IdP |
| IdP removed from the list | Old User and Identity objects remain | Delete the stale User and Identity objects |
| IdP renamed | Existing users get new identities and may not map to the old user | Avoid renaming. If unavoidable, clean up and re-map |


## 1.6 Configure authentication: related cluster settings

- Remove the temporary kubeadmin user only after an IdP works and a real user has cluster-admin: oc delete secret kubeadmin -n kube-system. This cannot be undone, so do it last.
- Token lifetime and inactivity: spec.tokenConfig in the OAuth resource (accessTokenMaxAgeSeconds, accessTokenInactivityTimeout). Default maximum age is 24 hours.
- Hide or customize the login page and the kubeadmin option through spec.templates if a task asks for it.
- List and revoke a user's tokens: oc get useroauthaccesstokens and oc delete useroauthaccesstokens &lt;name&gt;.

```
oc adm policy add-cluster-role-to-user cluster-admin alice      # give a real admin first
oc delete secret kubeadmin -n kube-system                       # then remove kubeadmin
oc patch oauth cluster --type merge -p '{"spec":{"tokenConfig":{"accessTokenMaxAgeSeconds":43200}}}'
```


## 1.7 Configure and synchronize OpenShift groups

Group sync copies LDAP groups and their members into OpenShift Group objects so that RBAC can be granted to groups instead of individuals. The sync is run by an administrator (or a CronJob) with oc adm groups sync, driven by a sync configuration file.


| Schema type | Use when |
|---|---|
| rfc2307 | Groups list members through an attribute such as member on a groupOfNames (most OpenLDAP and many enterprise directories) |
| activeDirectory | Users carry a memberOf-style attribute listing their groups |
| augmentedActiveDirectory | Active Directory with both the user query and an explicit group query |


```
# ldap-sync.yaml
kind: LDAPSyncConfig
apiVersion: v1
url: ldaps://ldap.example.com:636
bindDN: uid=svc-ocp,ou=services,dc=example,dc=com
bindPassword:
  file: /etc/secrets/bindPassword
ca: /etc/ldap-ca/ca.crt
insecure: false
rfc2307:
  groupsQuery:
    baseDN: ou=groups,dc=example,dc=com
    scope: sub
    derefAliases: never
    filter: (objectClass=groupOfNames)
  groupUIDAttribute: dn
  groupNameAttributes: [cn]
  groupMembershipAttributes: [member]
  usersQuery:
    baseDN: ou=people,dc=example,dc=com
    scope: sub
    derefAliases: never
  userUIDAttribute: dn
  userNameAttributes: [uid]          # must equal the IdP preferredUsername attribute
  tolerateMemberNotFoundErrors: false
  tolerateMemberOutOfScopeErrors: false
```


```
oc adm groups sync --sync-config=ldap-sync.yaml                 # dry run: prints what would change
oc adm groups sync --sync-config=ldap-sync.yaml --confirm       # apply
oc adm groups sync --sync-config=ldap-sync.yaml --whitelist=whitelist.txt --confirm
oc adm groups sync --type=openshift --sync-config=ldap-sync.yaml --confirm   # only groups already synced
oc get groups ; oc describe group ocp-admins
oc adm prune groups --sync-config=ldap-sync.yaml --confirm      # remove groups deleted in LDAP
```


> *Run without --confirm first. The dry run prints the groups and members the sync would write, which also exposes mapping mistakes. The whitelist file lists one LDAP group UID (the DN with rfc2307 and groupUIDAttribute dn) per line; a blacklist excludes groups.*


## 1.8 Resolve synchronization conflicts


| Conflict or error | Cause | Resolution |
|---|---|---|
| Two LDAP groups produce the same OpenShift group name | groupNameAttributes (for example cn) is the same in different OUs | Add groupUIDNameMapping to give explicit names, or change groupNameAttributes |
| Group already exists but is not managed by this LDAP source | A local group with the same name was created by hand, or by another source or OIDC groups claim | Delete or rename the manual group, then sync again. The sync marks groups with openshift.io/ldap.uid and openshift.io/ldap.url annotations |
| Member not found or out of scope | A member DN is not found by the users query, or sits outside its baseDN | Fix the query scope, or set the tolerate flags to true when stale members are expected |
| User is in the group but has no access | userNameAttributes does not match the name the user logs in with (preferredUsername) | Align the attributes. Use uid in both places in this lab |
| Group removed in LDAP still exists in OpenShift | Sync does not delete groups | oc adm prune groups --sync-config ... --confirm |
| OIDC groups claim and LDAP sync fight over a group | Both sources write the same Group object | Keep one source per group name, or use different group names per source |


```
# Explicit names for colliding groups (add to ldap-sync.yaml)
groupUIDNameMapping:
  "cn=devs,ou=eu,ou=groups,dc=example,dc=com": devs-eu
  "cn=devs,ou=us,ou=groups,dc=example,dc=com": devs-us

oc get group devs -o yaml | grep -A3 annotations       # who owns this group?
oc delete group devs                                    # remove the hand-made one, then re-sync
```


## 1.9 Maintain group synchronization on a scheduled basis

Run the same command from a CronJob inside the cluster. It needs a project, a service account, a ClusterRole that lets it manage groups, a ConfigMap with the sync file and whitelist, the bind-password Secret, and the CA ConfigMap.


```
oc new-project ldap-sync
oc create sa ldap-group-syncer -n ldap-sync
oc create secret generic ldap-bind --from-literal=bindPassword='<password>' -n ldap-sync
oc create configmap ldap-ca --from-file=ca.crt=ldap-ca.crt -n ldap-sync
oc create configmap ldap-group-syncer --from-file=ldap-group-sync.yaml=ldap-sync.yaml \
   --from-file=whitelist.txt -n ldap-sync

apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata: { name: ldap-group-syncer }
rules:
- apiGroups: [user.openshift.io]
  resources: [groups]
  verbs: [get, list, create, update]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata: { name: ldap-group-syncer }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: ldap-group-syncer }
subjects:
- { kind: ServiceAccount, name: ldap-group-syncer, namespace: ldap-sync }
```


```
apiVersion: batch/v1
kind: CronJob
metadata: { name: ldap-group-syncer, namespace: ldap-sync }
spec:
  schedule: "*/30 * * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 0
      template:
        spec:
          restartPolicy: Never
          serviceAccountName: ldap-group-syncer
          containers:
          - name: sync
            image: image-registry.openshift-image-registry.svc:5000/openshift/cli:latest
            command: ["/bin/bash", "-c"]
            args: ["oc adm groups sync --sync-config=/etc/config/ldap-group-sync.yaml --whitelist=/etc/config/whitelist.txt --confirm"]
            volumeMounts:
            - { name: config, mountPath: /etc/config }
            - { name: secrets, mountPath: /etc/secrets }
            - { name: ca, mountPath: /etc/ldap-ca }
          volumes:
          - { name: config, configMap: { name: ldap-group-syncer } }
          - { name: secrets, secret: { secretName: ldap-bind } }
          - { name: ca, configMap: { name: ldap-ca } }

# Test it now instead of waiting for the schedule
oc create job --from=cronjob/ldap-group-syncer test-sync -n ldap-sync
oc logs job/test-sync -n ldap-sync ; oc get groups
```


> *If the cli imagestream is not available in your cluster, check oc get is -n openshift, or use the oc client image from registry.redhat.io. Confirm the exact sync-config bindPassword form in the documentation page Syncing LDAP groups.*


### Traps

- Using the wrong namespace for the Secret or ConfigMap: they must be in ldap-sync, not openshift-config.
- Forgetting the ClusterRoleBinding. The job runs, then fails with a forbidden error on groups.
- Schedule syntax. The exam may specify hourly or a fixed time; double-check the five cron fields and the cluster time zone.
- Persistence: a CronJob is declarative and survives restarts. A one-off oc adm groups sync run does not satisfy a task that asks for ongoing sync.

## 1.10 Configure RBAC roles with users and groups


| Default role | Grants |
|---|---|
| cluster-admin | Everything, cluster-wide |
| admin / edit / view | Project-level full control (including RBAC) / change resources / read only |
| cluster-reader | Read most resources across the cluster |
| basic-user, self-provisioner | Get own info / create new projects |


```
oc adm policy add-cluster-role-to-group cluster-admin ocp-admins
oc adm policy add-cluster-role-to-user cluster-reader bob
oc adm policy add-role-to-group edit developers -n shop
oc adm policy add-role-to-user view carol -n shop
oc create rolebinding qa-view --clusterrole=view --group=qa -n shop

oc adm policy who-can delete pods -n shop            # who has this permission
oc auth can-i create deployments -n shop --as=bob   # test a user's access
oc get rolebinding,clusterrolebinding -A | grep -i developers

# Custom role
oc create role pod-reader --verb=get,list,watch --resource=pods -n shop
oc create clusterrole node-viewer --verb=get,list --resource=nodes

# Stop all authenticated users creating projects (and keep it after upgrades)
oc patch clusterrolebinding.rbac self-provisioners -p '{"metadata":{"annotations":{"rbac.authorization.kubernetes.io/autoupdate":"false"}}}'
oc patch clusterrolebinding.rbac self-provisioners -p '{"subjects": null}'
```


> *Bind roles to groups, not individuals, whenever the task allows it. The self-provisioner change is a classic persistence trap: without the autoupdate annotation the binding is restored during upgrades.*


## 1.11 Create and use authentication tokens with kubeconfig files


### User tokens (OAuth)


```
oc whoami -t                                   # your current token
oc login --token=sha256~<token> --server=https://api.<cluster>.<domain>:6443
# Browser token page: https://oauth-openshift.apps.<cluster>.<domain>/oauth/token/request
```


### Service account tokens and a standalone kubeconfig


```
oc create sa ci-bot -n app
oc adm policy add-role-to-user edit -z ci-bot -n app
TOKEN=$(oc create token ci-bot -n app --duration=24h)      # short-lived

# Long-lived token (use only when the task requires it)
apiVersion: v1
kind: Secret
metadata:
  name: ci-bot-token
  namespace: app
  annotations: { kubernetes.io/service-account.name: ci-bot }
type: kubernetes.io/service-account-token
# then: TOKEN=$(oc get secret ci-bot-token -n app -o jsonpath='{.data.token}' | base64 -d)

# Build the kubeconfig
oc config set-cluster ocp --server=https://api.<cluster>.<domain>:6443 \
  --certificate-authority=ca.crt --embed-certs=true --kubeconfig=ci.kubeconfig
oc config set-credentials ci-bot --token="$TOKEN" --kubeconfig=ci.kubeconfig
oc config set-context ci --cluster=ocp --user=ci-bot --namespace=app --kubeconfig=ci.kubeconfig
oc config use-context ci --kubeconfig=ci.kubeconfig
KUBECONFIG=ci.kubeconfig oc whoami ; KUBECONFIG=ci.kubeconfig oc get pods
```


> *Get the API server CA from an existing working kubeconfig: oc config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d &gt; ca.crt. Use --insecure-skip-tls-verify=true only if the task allows it.*


## 1.12 Create and use authentication certificates with kubeconfig files

A client certificate maps the certificate subject to an identity: CN becomes the username and each O becomes a group. Issue it through the Kubernetes CertificateSigningRequest API so the API server trusts it, then grant RBAC to that username or group.


```
openssl genrsa -out alice.key 2048
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice-cert/O=ocp-admins"

cat <<EOF | oc apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata: { name: alice-cert }
spec:
  request: $(base64 -w0 < alice.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: [client auth]
EOF

oc adm certificate approve alice-cert
oc get csr alice-cert -o jsonpath='{.status.certificate}' | base64 -d > alice.crt

oc config set-credentials alice-cert --client-certificate=alice.crt --client-key=alice.key \
  --embed-certs=true --kubeconfig=alice.kubeconfig
oc config set-cluster ocp --server=https://api.<cluster>.<domain>:6443 \
  --certificate-authority=ca.crt --embed-certs=true --kubeconfig=alice.kubeconfig
oc config set-context alice --cluster=ocp --user=alice-cert --kubeconfig=alice.kubeconfig
oc config use-context alice --kubeconfig=alice.kubeconfig

oc adm policy add-cluster-role-to-user cluster-reader alice-cert    # RBAC for the CN
KUBECONFIG=alice.kubeconfig oc whoami ; KUBECONFIG=alice.kubeconfig oc get nodes
```


### Traps

- Forgetting to approve the CSR, or using the wrong signerName. Client certificates need kubernetes.io/kube-apiserver-client.
- RBAC bound to a name that does not match the CN. oc whoami prints the identity the API server sees.
- Writing the certificate and key outside the kubeconfig without --embed-certs when the task asks for a self-contained file.
- Expiry: if the task sets a lifetime, use expirationSeconds (minimum 600) and confirm it with openssl x509 -noout -dates -in alice.crt.

## 1.13 Where to look in the documentation


| Task | Documentation area (Authentication and authorization book) |
|---|---|
| LDAP, OpenID IdP YAML | Understanding identity provider configuration, then Configuring an LDAP identity provider and an OpenID Connect identity provider |
| Group sync | Syncing LDAP groups, including the sync configuration examples and automatic syncing |
| RBAC commands | Using RBAC to define and apply permissions |
| Token and kubeconfig | Managing user-owned OAuth access tokens; Using service accounts in applications |
| Certificates | CertificateSigningRequest in the Kubernetes docs section and the oc adm certificate command help |
| Command help | oc adm groups sync --help, oc config --help, oc adm policy --help |


## 1.14 Exam-style practice tasks


> *Time yourself. The target is under 25 minutes per task using only the product docs. Do each from a clean state at least twice.*


| # | Task | Done when (verify like a grader) |
|---|---|---|
| 1 | Add an LDAP identity provider named corp-ldap using the supplied bind account, CA and base DN, without removing existing providers | oc get co authentication is healthy; oc login -u alice works; oc get identity shows corp-ldap:... |
| 2 | Add a Red Hat SSO OIDC provider named rhsso with the supplied client and issuer; users from both providers can log in | A Keycloak user logs in on the web console; identities exist for both providers; no claim conflict errors |
| 3 | Synchronize the LDAP groups ocp-admins and developers, resolve the name collision on devs, and give ocp-admins cluster-admin | oc get groups shows the right members; alice can run oc get nodes; the colliding groups have distinct names |
| 4 | Configure group sync to run every 30 minutes using a CronJob in project ldap-sync | oc get cronjob ldap-group-syncer exists; a test job from it succeeds; changing LDAP membership appears after the job runs |
| 5 | Give developers edit on project shop, give qa view on shop, prevent project self-provisioning cluster-wide | oc auth can-i checks per user; a normal user cannot oc new-project; the autoupdate annotation is false |
| 6 | Create ci.kubeconfig for service account ci-bot (token) and alice.kubeconfig (client certificate with group ocp-admins) | KUBECONFIG=ci.kubeconfig oc whoami shows the service account; alice.kubeconfig authenticates and is authorized by the group binding |


## 1.15 Chapter 1 checklist and quick-fire questions

- I can add, edit and remove an IdP without damaging the others, and I wait for the authentication operator each time.
- I know the Secret key names (bindPassword, clientSecret) and the ConfigMap key (ca.crt), and which namespace they live in.
- I can state what claim, add and lookup do, and which to use for overlapping users.
- I can write a sync config from memory for rfc2307, and run a dry run before --confirm.
- I can build the sync CronJob with its ServiceAccount, ClusterRole, ClusterRoleBinding, ConfigMap and Secret, and trigger a test job.
- I can build both a token kubeconfig and a certificate kubeconfig and prove them with oc whoami.

| Question | Strong answer (outline) |
|---|---|
| A user logs in through the new IdP but sees no projects. Why? | No RBAC for the user or a group they belong to. Check oc get identity for the username, oc describe group for membership (and that userNameAttributes equals preferredUsername), and bind a role. |
| Login fails with a message that the user is already mapped. What do you do? | Two IdPs produce the same username with claim mapping. Decide whether it is one person (use add), or different people (map a unique attribute), then delete the stale User and Identity. |
| Sync reports a group already exists. What do you do? | Inspect annotations for owner, delete or rename the manually created group, or use groupUIDNameMapping if two LDAP groups collide, then re-run the sync. |
| Why use a CronJob rather than running the sync manually? | It is declarative and keeps group membership current, which satisfies the persistence rule and the task wording about ongoing sync. |


[Overview](EX380-Overview) | [Next: Chapter 2](EX380-Ch2-OADP-Backup-and-Restore)
