##### IBM DataStage can be installed on IBM Cloud Pak for Data (CP4D) that is running on an on‑premises Red Hat OpenShift cluster. The only constraints are that the OpenShift version, CP4D version, licensing, and infrastructure prerequisites (CPU, memory, storage, networking, and entitlement) must meet the certified requirements documented by IBM.
 
---
 
## 1. Why It Works on On‑Premise OpenShift  
 
| **Aspect** | **Supported on‑premise** | **Explanation** |
|------------|--------------------------|-----------------|
| **Platform** | Red Hat OpenShift 4.8 – 4.12 (or later) | CP4D is delivered as a set of Kubernetes Operators that run on any OpenShift cluster, whether it lives in a public cloud (IBM Cloud, AWS, Azure) or in a private data‑center. |
| **Container Registry** | IBM Container Registry (icr.io) or a mirrored internal registry | The on‑prem cluster can pull the licensed CP4D/DataStage images as long as a valid IBM **Entitlement Key** is provided. |
| **Licensing** | Enterprise License Agreement (ELA), Subscription, or Pay‑as‑you‑go | Licensing is independent of the underlying infrastructure; you simply attach the entitlement to the CP4D installation. |
| **Network & Security** | Private network, VPN, or direct‑connect to IBM services | All required CP4D components (control plane, metadata DB, DataStage engine) communicate internally via service mesh or standard Kubernetes networking. External connectivity is only needed for image pulls and optional SaaS services (e.g., IBM Cloud Pak for Data catalog). |
| **Persistence** | On‑prem CSI storage (OpenShift‑Local, Ceph, Portworx, etc.) | CP4D’s operators expect a dynamic storage class that provides block‑level PVs for DataStage runtime and metadata. Any CSI‑compatible storage that meets the size/capacity guidelines works. |
 
---
 
## 2. Full Pre‑requisite Checklist for an On‑Premise Deployment  
 
| **Category** | **Requirement** | **On‑Premise Considerations** |
|--------------|-----------------|------------------------------|
| **OpenShift** | Version 4.8 – 4.12 (or newer) | Verify the cluster is fully patched. Use Red Hat’s **Cluster Version Operator (CVO)** to confirm the release. |
| **Cluster Capacity** | ≥ 6 worker nodes; each ≥ 8 vCPU, 32 GB RAM, 200 GB SSD (per node) | On‑premise sizing often follows a “capacity planning” worksheet; adjust if you expect heavy concurrent DataStage jobs. |
| **Persistent Storage** | Dynamic CSI storage class (e.g., **ocs-storagecluster**, **portworx**) with at least 500 GB total for DataStage runtime | Ensure the storage class supports **ReadWriteOnce** and is replicated according to your RPO/RTO policies. |
| **Entitlement** | IBM Entitlement Key secret in the `cp4d` namespace (`ibm-entitlement-key`) | Create the secret manually or via the CP4D installer UI. The secret must be accessible to all CP4D operator pods. |
| **Licensing** | Valid CP4D license that includes DataStage (add‑on or bundled) | Check the **License Management** page in the CP4D console; the DataStage service will be hidden if the entitlement is missing. |
| **Network** | Ingress/LoadBalancer with TLS; internal service mesh (Istio) enabled | On‑premise clusters often use a **F5** or **HAProxy** ingress; configure the host‑names and certificates accordingly. |
| **Identity Management** | IBMid, LDAP, or OIDC integrated with OpenShift | Align the CP4D authentication provider with your corporate SSO for a seamless user experience. |
| **Metadata DB** | Embedded PostgreSQL (default) or external PostgreSQL 12+ | If you prefer an external DB for HA, provision it in a separate namespace and expose it via a ClusterIP service. |
| **Monitoring & Logging** | Prometheus & Grafana (bundled in CP4D) plus optional **Elastic Stack** | On‑premise may already have a monitoring platform; you can forward CP4D metrics to it using the Prometheus remote‑write endpoint. |
| **Security Scanning** | Image vulnerability scan (Trivy, IBM Security Advisor) | Run the scan on the `icr.io/cpopen/cp4d-data-stage-operator` image before pulling to production. |
| **CLI Tools** | `oc`, `cloudctl`, `ibmcloud` (v2.12+) | Install on a workstation that has network access to the OpenShift API endpoint. |
 
---
 
## 3. Installation Overview (On‑Premise)
 
Below is a concise, step‑by‑step flow that you can follow on an on‑premise OpenShift cluster. All commands assume you are logged in as a user with **cluster‑admin** rights.
 
| **Step** | **Command / Action** | **Purpose** |
|----------|----------------------|-------------|
| 1️⃣ | `oc version` <br> `oc get nodes` | Verify OpenShift version and node health. |
| 2️⃣ | Create entitlement secret: <br> ```bash<br>oc create secret docker-registry ibm-entitlement-key \<br>--docker-server=icr.io \<br>--docker-username=cp \<br>--docker-password=<ENTITLEMENT_KEY> \<br>--docker-email=you@example.com \<br>-n cp4d<br>``` | Allows the cluster to pull licensed CP4D images. |
| 3️⃣ | Install CP4D (if not yet present). Use IBM’s **cloud-pak-deployer** script or the UI: <br> ```bash<br>cloudctl cp4d install --namespace cp4d --license <LICENSE_FILE> --accept‑all‑licenses<br>``` | Deploys the CP4D operators, including the DataStage operator catalog entry. |
| 4️⃣ | Verify CP4D pods are Running: <br> `oc get pods -n cp4d -l component=cpd-operator` | Ensures the control plane is healthy. |
| 5️⃣ | Create DataStage service: <br> ```bash<br>cloudctl cp4d service create data-stage \<br>--name ds-prod \<br>--namespace cp4d \<br>--metadata-db postgresql://<USER>:<PWD>@<HOST>:5432/dsmeta \<br>--cpu 2 --memory 8Gi<br>``` | Instantiates the DataStage engine and associated services. |
| 6️⃣ | Verify DataStage pods: <br> `oc get pods -n cp4d -l app=data-stage` | All pods should be **Running** and **Ready**. |
| 7️⃣ | Open DataStage Designer UI: <br> `https://<cp4d‑ingress>/v2/data-stage` | Log in with your IBMid/LDAP and start building jobs. |
| 8️⃣ | Run a sample job against a test data source (e.g., a local PostgreSQL). | Confirms end‑to‑end connectivity and runtime configuration. |
 
**Tip:** If you already have an existing CP4D deployment on the same cluster, you can skip step 3 and go straight to creating the DataStage service (step 5).
 
---
 
## 4. Key Differences Between Cloud‑Hosted vs. On‑Premise  
 
| **Aspect** | **Public Cloud (IBM Cloud, AWS, Azure)** | **On‑Premise OpenShift** |
|------------|------------------------------------------|--------------------------|
| **Image Pull** | Direct from IBM Container Registry over the internet. | May require a **proxy** or a mirrored internal registry if internet access is restricted. |
| **Storage** | Often uses IBM Cloud Block/ File Storage (automatically provisioned). | Must provision a CSI driver (Ceph, Portworx, OpenShift‑Local) and ensure it meets performance SLAs. |
| **Network** | Public endpoints (ingress) are automatically DNS‑registered. | You need to configure DNS, certificates, and possibly an **IngressController** (e.g., F5). |
| **Support** | IBM Cloud Pak Support can see the environment automatically. | Support tickets must include cluster diagnostics (`oc adm must-gather`) because IBM cannot directly access the on‑prem hardware. |
| **Scaling** | Can request additional worker nodes via cloud provider API. | Scaling is a capacity‑planning exercise; you must add physical/virtual nodes manually and update the OpenShift node pool. |
 
---
 
## 5. Common Gotchas & How to Resolve Them  
 
| **Problem** | **Symptoms** | **Resolution** |
|-------------|--------------|----------------|
| **Entitlement secret missing or malformed** | `ImagePullBackOff` for DataStage pods. | Re‑create the secret with the exact key; run `oc get secret ibm-entitlement-key -o yaml` to verify the `dockerconfigjson` field. |
| **Insufficient storage class** | PVCs stay in `Pending`. | Ensure the storage class has the **`allowVolumeExpansion: true`** flag and enough free capacity; bind the PVC to the correct class using `storageClassName`. |
| **OpenShift version mismatch** | Operator fails to install (`FailedCreate` events). | Upgrade the cluster to a supported version (4.8‑4.12) or apply the **compatible CP4D patch**. |
| **NetworkPolicy blocks DB** | DataStage logs show “could not connect to metadata DB”. | Add an `allow-from` rule for the DataStage pods to reach the PostgreSQL service on port 5432. |
| **License not recognized** | UI shows “DataStage not available”. | Verify that the license file includes the `DataStage` product code; re‑upload via the CP4D **License Management** UI. |
| **Resource limits too low** | Jobs terminate with `OOMKilled`. | Increase the **CPU/Memory** limits in the DataStage Service CR (`spec.resources`). |
 
---
 
## 6. Sample Minimal YAML for DataStage Service (On‑Prem)
 
```yaml
apiVersion: dataengine.ibm.com/v1
kind: DataStageService
metadata:
  name: ds-prod
  namespace: cp4d
spec:
  size: small            # options: small, medium, large
  resources:
    requests:
      cpu: "2"
      memory: "8Gi"
    limits:
      cpu: "4"
      memory: "16Gi"
  metadataDB:
    url: "postgresql://dsadmin:password@postgresql-cp4d.cp4d.svc.cluster.local:5432/dsmeta"
  storage:
    class: ocs-storagecluster
    size: "500Gi"
  imagePullSecrets:
  - name: ibm-entitlement-key
```
 
Apply with `oc apply -f ds-service.yaml`. The operator will create the necessary Deployments, Services, and PVCs automatically.
 
---
 
## 7. Next Steps for Your Organization  
 
1. **Run a sizing workbook** – IBM provides a **CP4D Sizing Guide** that helps you estimate node count based on expected concurrent DataStage jobs.  
2. **Create a proof‑of‑concept (PoC) cluster** – Deploy a small CP4D instance on a single‑node OpenShift sandbox to validate licensing and connectivity.  
3. **Engage IBM Support / Partner** – If you have a **Partner Premier** or **IBM Champion** relationship, request a **deployment checklist** tailored to your hardware.  
4. **Document the network policy** – Capture the required inbound/outbound ports (443, 8443, 5432, etc.) and share with your security team.  
5. **Plan for upgrades** – CP4D releases a new patch roughly every quarter; ensure you have a documented rollback plan for the DataStage operator.  
 
---
 
### Closing Note  
 
#### Installing IBM DataStage on IBM Cloud Pak for Data within an on‑premises OpenShift environment is fully supported and follows the same operator‑driven workflow used in public cloud deployments. The critical elements are **matching the certified OpenShift version, providing a valid IBM entitlement, provisioning adequate persistent storage, and configuring the network and identity integrations** to align with your corporate policies.


