# **Pre‑requisites for Installing IBM DataStage on IBM Cloud Pak for Data (CP4D)**  
 
##### Below is a comprehensive checklist that combines the core technical, licensing, and operational requirements you must satisfy before you can successfully deploy IBM DataStage (the **DataStage engine** that lives inside the **DataStage Service**) on an IBM Cloud Pak for Data instance. The list is organized into logical groups and includes recommended best‑practice settings to help you avoid common pitfalls.
 
| **Category** | **Requirement** | **Details / Recommended Settings** | **Why It Matters** |
|--------------|-----------------|-----------------------------------|--------------------|
| **Infrastructure & Platform** | **Supported Kubernetes version** | Red Hat OpenShift 4.8‑4.12 (or the equivalent OpenShift‑compatible K8s version) | CP4D is certified only on these OpenShift releases; mismatched versions can cause installer failures. |
| | **Cluster size** | Minimum 6 worker nodes, each with ≥ 8 vCPU, 32 GB RAM, and 200 GB SSD storage (per node). | DataStage workloads can be CPU‑intensive; the recommended size ensures sufficient capacity for concurrent jobs and scaling. |
| | **Persistent storage** | Dynamic CSI‑provisioned storage class (e.g., **ocs-storagecluster**). Provision at least 500 GB of block storage for the **DataStage runtime** and **metadata**. | DataStage stores job logs, temporary data, and repository artifacts; persistent volumes must survive pod restarts. |
| | **Network** | Ingress/LoadBalancer with TLS termination; internal service mesh (Istio/Service Mesh) enabled. Ports 443 (HTTPS) and 8443 (internal admin) must be open between CP4D pods. | Secure communication and proper routing of API calls are required for the CP4D control plane and DataStage services. |
| **IBM Cloud Pak for Data Prerequisites** | **CP4D version** | CP4D 4.8.x or later (4.9.x recommended). | DataStage is delivered as a **cloud‑native service** in CP4D 4.8+. Older versions lack the operator and catalog entries. |
| | **Operator Hub access** | Ability to pull images from **IBM Container Registry** (icr.io) or an internal mirrored registry. You must have a valid **IBM Entitlement Key** for the CP4D‑DataStage images. | Without the entitlement key the cluster cannot authenticate to pull the licensed DataStage images. |
| | **IBM Cloud Pak for Data license** | Valid subscription that includes **DataStage** (either as a separate add‑on or part of an **Enterprise License Agreement**). | Licensing enforcement is done at the CP4D control plane; an unlicensed deployment will be blocked. |
| **Security & Compliance** | **Service accounts & RBAC** | Create a dedicated service account with `admin` role for the DataStage operator; restrict `cluster‑admin` privileges to a minimal set. | Proper RBAC prevents privilege escalation and meets governance standards. |
| | **TLS certificates** | Provide a trusted CA‑signed certificate for the Ingress or use the OpenShift default router certs. | DataStage communication is encrypted; self‑signed certs can cause validation errors. |
| | **Image security scanning** | Run a vulnerability scan (e.g., **Trivy**, **IBM Security Advisor**) on the DataStage container images before deployment. | Early detection of CVEs avoids compliance violations and runtime security incidents. |
| **Operational & Tooling** | **IBM Cloud Pak CLI** (`ibmcloud` and `cloudctl`) installed locally | Version 2.12+; configure to point at the target OpenShift cluster. | Required to interact with CP4D operators and to trigger the DataStage service creation. |
| | **Helm 3** (optional) | Not mandatory for CP4D, but useful for custom chart overrides. | Enables fine‑tuning of resource limits if you need to adapt the default charts. |
| | **Monitoring** | Prometheus‑based monitoring stack (already part of CP4D) plus optional **Grafana** dashboards for DataStage. | Allows you to observe job performance, resource utilization, and detect anomalies early. |
| **DataStage‑Specific** | **DataStage Engine Image** | `icr.io/cpopen/cp4d-data-stage-operator:latest` (or version‑locked tag). | Must match the CP4D version; mismatched tags lead to compatibility errors. |
| | **Metadata repository** | Use the embedded **CP4D PostgreSQL** instance or an external PostgreSQL 12+ cluster. Provide connection details during service creation. | DataStage stores job definitions, execution logs, and audit data in the metadata DB. |
| | **User authentication** | IBMid, LDAP, or OpenID Connect (OIDC) integrated with CP4D. Ensure the users who will run jobs have the **DataStage Developer** role. | Guarantees proper access control and auditability of job runs. |
| | **Job runtime resources** | Define default CPU/Memory limits for the DataStage engine pods (e.g., 2 vCPU, 8 GB RAM). Adjust based on expected job complexity. | Prevents pod evictions due to resource contention. |
| | **Data connectivity** | At least one **DataStage connector** (e.g., JDBC, ODBC, IBM Db2, Snowflake) with network reachability from the CP4D cluster. | DataStage jobs need source/target data; connectivity must be tested before first job execution. |
 
### Step‑by‑Step High‑Level Installation Flow
 
1. **Validate Cluster Readiness** – Run `oc get nodes` and `oc get storageclass` to confirm the required node specs and storage class are present.  
2. **Configure Entitlement** – Create a secret in the `cp4d` namespace:  
   ```bash
   oc create secret docker-registry ibm-entitlement-key \
       --docker-server=icr.io \
       --docker-username=cp \
       --docker-password=<ENTITLEMENT_KEY> \
       --docker-email=you@example.com
   ```
3. **Deploy CP4D (if not already)** – Follow IBM’s CP4D installation guide, ensuring the **DataStage operator** catalog entry is enabled.  
4. **Create DataStage Service** – Via the CP4D UI or CLI:  
   ```bash
   cloudctl cp4d service create data-stage \
       --name my-data-stage \
       --namespace cp4d \
       --metadata-db <POSTGRES_URL> \
       --cpu 2 --memory 8Gi
   ```
5. **Verify Pods** – `oc get pods -n cp4d -l app=data-stage` should show all pods in `Running` state.  
6. **Test a Sample Job** – Use the DataStage Designer UI to import a sample job and execute it against a test data source.  
 
### Common Pitfalls & Mitigations
 
| **Pitfall** | **Symptom** | **Mitigation** |
|-------------|-------------|----------------|
| Missing entitlement secret | Pull errors: `manifest for icr.io/... not found` | Re‑create the secret with the correct key; verify `oc get secret ibm-entitlement-key -o yaml`. |
| Insufficient storage class | PVC stuck in `Pending` | Ensure the storage class supports **ReadWriteOnce** and has enough free capacity. |
| Incompatible OpenShift version | Operator fails to install | Upgrade the cluster to a supported OCP release before proceeding. |
| Network policy blocks DB access | DataStage cannot connect to metadata DB | Adjust `NetworkPolicy` objects or whitelist the DB endpoint. |
| Unlicensed CP4D | Service creation returns “License not found” | Verify the license file includes the DataStage entitlement; contact IBM licensing team if needed. |
 
### Quick Reference Table
 
| **Item** | **Value/Action** |
|----------|------------------|
| Minimum OpenShift version | 4.8‑4.12 |
| CP4D version | 4.8+ (4.9 recommended) |
| Worker node spec | 8 vCPU, 32 GB RAM, 200 GB SSD |
| Storage class | Dynamic CSI (e.g., ocs‑storagecluster) |
| Entitlement secret name | `ibm-entitlement-key` |
| DataStage operator image | `icr.io/cpopen/cp4d-data-stage-operator:<version>` |
| Default engine resources | 2 vCPU, 8 GB RAM |
| Metadata DB | Embedded PostgreSQL or external PostgreSQL 12+ |
| Required role for developers | **DataStage Developer** |
| CLI tools | `oc`, `cloudctl`, `ibmcloud` (v2.12+) |
 


