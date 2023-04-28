# ﻿Microsoft Defender for Cloud - Privileged container detected.

## MITRE ATT&CK® tactics: Privilege Escalation.

![New-techniques-and-re-categorization-of-existing-techniques](https://user-images.githubusercontent.com/37386067/233750250-6303066c-670c-4609-a6d0-bb79fcb04919.png)
Reference: https://www.microsoft.com/en-us/security/blog/2022/12/07/mitigate-threats-with-the-new-threat-matrix-for-kubernetes/


**Security Alert Concern:** <br/>
Kubernetes audit log analysis detected a new privileged container. A privileged container has access to the node's resources and breaks the isolation between containers. If compromised, an attacker can use the privileged container to gain access to the node.


### 1 - Detection:

The Defender for Cloud Alert provides all the details to identify and fix the vulnerable workload. In the image below we can find the Object name, Container name, Image name, and the name

![mdc](https://user-images.githubusercontent.com/37386067/233750653-619cd105-d3c6-40f1-8ee0-25315faa203a.png)


### 2 - Assessment:

Checking the workloads in the cluster to identify the deployment based on the Defender for Cloud Object name(Deploy):

![check](https://user-images.githubusercontent.com/37386067/233750679-016f75d8-2eee-4898-a3d4-3bad99d45ec0.png)

**2.1 - Exploiting the Vulnerability: <br/>**

An Hacker with access to the Privileged container can perform downloads and execute anything using the container bash session.

Performing a simple (not real) exploit test, I am able to download my tool and run it against to the environment.
I did retrieve the current user details, the disks for all the devices and the content of the _cgroups_. 

![exploit-test](https://user-images.githubusercontent.com/37386067/233749733-6f7913e4-75b7-49a5-92f6-a85f74110444.png)


**2.2 Detect the Escalation issue:**

Editing the deployment we can see the container name system-monitor and the escalation parameters below set to true:
<br/>
_ allowPrivilegeEscalation: True_
 _privileged: True_

![detection](https://user-images.githubusercontent.com/37386067/233746181-75710f92-5820-4d10-a4fb-f776634070dd.png)





### 3 - Remediation:

allowPrivilegeEscalation: 
Controls whether a process can gain more privileges than its parent process. This bool directly controls whether the no_new_privs flag gets set on the container process. allowPrivilegeEscalation is always true when the container:
is run as privileged, or
has CAP_SYS_ADMIN 

Fix the container setting the parameters to false and save it:
 allowPrivilegeEscalation: false
 privileged: false

![remediated](https://user-images.githubusercontent.com/37386067/233746149-e2d7015f-9594-4559-b9ab-0901ffdab307.png)


 
Reference: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/