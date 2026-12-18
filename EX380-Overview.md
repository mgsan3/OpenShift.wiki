# How to Use This Guide

Each chapter maps to one objective group on Red Hat's EX380 page, and every bullet under that group is covered in the same order. A chapter gives you the concepts you need, a lab procedure, the exact commands and YAML to practise, the verification step an examiner would use, the traps that cost marks, and exam-style tasks to time yourself on.


| Exam fact | Detail |
|---|---|
| Format | Performance-based, 4 hours, live OpenShift Container Platform 4.22 cluster |
| Documentation | Product documentation is available during the exam. No outside help |
| Persistence rule | Configurations and services must persist and keep working across the normal platform lifecycle without manual intervention |
| Results | Total score only, emailed by Red Hat Certification Central, usually within 3 US business days |
| Versions | Multiple exam versions are in use. Check the Exam Objectives by Version PDF for your booking |
| Recommended preparation | DO280 and DO380, or comparable advanced OpenShift administration experience |


## Chapter map and suggested time


| Chapter | Objective group | Time share | Status |
|---|---|---|---|
| 1 | Configure and manage OpenShift authentication and identities | 18% | Included |
| 2 | Back up and restore applications with OADP | 14% | Included |
| 3 | Manage workloads with cluster partitioning | 12% | Next |
| 4 | Manage workloads with pod scheduling | 8% | Planned |
| 5 | Implement OpenShift GitOps | 22% | Planned |
| 6 | Manage cluster monitoring and metrics | 10% | Planned |
| 7 | Provision and inspect cluster logging | 16% | Planned |


> *Time share is my suggested weighting for your study time, not Red Hat's scoring weights, which are not published.*


## Habits that earn marks on every task

- Read the whole task first and note every acceptance criterion (names, namespaces, schedules, retention).
- Use the exact names the task gives you. A correct config with the wrong object name scores zero.
- Verify like a grader: log in as the user, restore the data, trigger the alert, query the log.
- Persistence: prefer declarative objects (CRs, CronJobs, MachineConfigs) over one-off commands, and check the object survives a node or operator restart.
- Check cluster health after every platform change: oc get co and oc get mcp.
- Time-box each task, flag it, and come back. Start anything that triggers a slow rollout first.

[Back to Home](Home)
