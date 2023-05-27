# Microsoft Defender for Cloud - Role binding to the cluster-admin role detected (Preview)

## MITRE ATT&CK® tactics: Persistence

![image](https://github.com/riquetta/KUBERNETES-SECURITY/assets/37386067/1cf3aea5-059e-4f18-96e2-5a306f49a1b3)

Reference: https://www.microsoft.com/en-us/security/blog/2022/12/07/mitigate-threats-with-the-new-threat-matrix-for-kubernetes/

**Security Alert concern:
Kubernetes audit log analysis detected a new binding to the cluster-admin role which gives administrator privileges.
Unnecessary administrator privileges might cause privilege escalation in the cluster.


### 1 - MDfC Detection:

The Defender for Cloud Alert provides all the details to identify and fix the vulnerable workload. In the image below we can find the ClusterRoleBinding name, Subject kind, and the Username:

![image](https://github.com/riquetta/KUBERNETES-SECURITY/assets/37386067/5029fc68-7d53-4e03-bfc8-4af3c78a4a94)



### 2 - Assessment:

Checking the cluster roles binding in the cluster to identify the binding based on the Defender for Cloud ClusterRoleBinding name.
Remember that clusterrole and clusterrolebinding are not namespaced. 

* I like to use the grep first to check if there is any other match for that name.

Command: _kubectl get clusterrolebinding | grep superadmin_

Command to check the permissions on it: _kubectl describe clusterrolebinding superadmin_

![image](https://github.com/riquetta/KUBERNETES-SECURITY/assets/37386067/34821204-d1cb-4287-bdae-9694f6d68961)


### __3 - Remediation:

Normally the remediation on this would be change the permissions to the binding, instead of it I'd delete the current binding as recreate it as per the needs, including a more accurate name based on the needed permissions.


![image](https://github.com/riquetta/KUBERNETES-SECURITY/assets/37386067/ea341791-52ce-4792-bacf-bfba91053ac6)

Example creating a new Clusterrolebinding for a user: kubectl create clusterrolebinding viewer-binding-ka --clusterrole=view --user=kubernetes-admin


![image](https://github.com/riquetta/KUBERNETES-SECURITY/assets/37386067/1df080e9-1679-480d-a333-9f91956a27c8)



Learn more about Kubernetes RBAC:

https://kubernetes.io/docs/reference/access-authn-authz/rbac/
