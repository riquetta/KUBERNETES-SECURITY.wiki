# Microsoft Defender for Cloud - Container with a sensitive volume mount detected (Preview)

## MITRE ATT&CK® tactics: Privilege Escalation.

![image](https://user-images.githubusercontent.com/37386067/235257780-ec624876-5dfd-4ff8-a8ad-0db75ef9c0a5.png)

Reference: https://www.microsoft.com/en-us/security/blog/2022/12/07/mitigate-threats-with-the-new-threat-matrix-for-kubernetes/


_Security Alert Concern:_
Kubernetes audit log analysis detected a new container with a sensitive volume mount. The volume that was detected is a hostPath type which mounts a sensitive file or folder from the node to the container. If the container gets compromised, the attacker can use this mount for gaining access to the node.


### 1 - MDfC Detection:
The Defender for Cloud Alert provides all the details to identify and fix the vulnerable workload. In the image below we can find the Object name, Container name, sensitive mount path and the name:

![image](https://user-images.githubusercontent.com/37386067/235258228-ff48a73d-9b2f-40e8-8d95-30c7dc7904a0.png)


2 - Assessment:

Checking the workloads in the cluster to identify the deployment based on the Defender for Cloud Object name(Deploy):

![image](https://user-images.githubusercontent.com/37386067/235258435-cd474551-a670-4abf-93b7-7ef9a7c89de1.png)


2.1 - Detecting the sensitive mount path:

Editing the deployment we can see the sensitive mount path as per the MDfC alert '/' and the mount name _host-filesystem_:

![image](https://user-images.githubusercontent.com/37386067/235259216-2aa26574-3016-43e5-b9f3-3e6a43866763.png)


### 3 - Remediation:
"Warning:
HostPath volumes present many security risks, and it is a best practice to avoid the use of HostPaths when possible. When a HostPath volume must be used, it should be scoped to only the required file or directory, and mounted as ReadOnly.

If restricting HostPath access to specific directories through AdmissionPolicy, volumeMounts MUST be required to use readOnly mounts for the policy to be effective."

Assuming the hostpath is required in this test, I changed the parameters to a restricted folder as well as I set the mount as a read-only into the container.

_Note: In a production scenarios always refer to the best practice's, make use of persistent volumes along with Azure disks to avoid security issues._

![image](https://user-images.githubusercontent.com/37386067/235260241-d10bd874-21da-436a-ba20-3de062c21a1b.png)


References:
https://kubernetes.io/docs/concepts/storage/volumes/
