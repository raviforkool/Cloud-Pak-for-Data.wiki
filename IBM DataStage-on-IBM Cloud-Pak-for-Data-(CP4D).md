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
 


# IBM Cloud Pak for Data (CP4D) on an on‑premises Red Hat OpenShift cluster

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


# IBM DataStage Licensing – Cost Overview (Excluding the OpenShift Platform License)

##### Below is a structured summary of the **licensing models**, the **typical cost‑drivers**, and **how to obtain a precise price quote** for IBM DataStage when it is consumed as a service inside **IBM Cloud Pak for Data (CP4D)**. The numbers shown are **illustrative ranges** based on publicly available IBM pricing guidance (as of the most recent public catalog). Exact figures can only be confirmed by your IBM Account Team, a certified IBM Business Partner, or through the **IBM Cloud Pak Pricing Calculator**.
 
| **License Type** | **Description** | **Typical Billing Unit** | **Illustrative Price Range (USD)** | **When to Choose** |
|------------------|-----------------|--------------------------|-----------------------------------|--------------------|
| **Subscription – “DataStage on CP4D”** | Full‑stack, container‑native DataStage engine delivered as a managed service inside CP4D. Includes software updates, patches, and standard IBM support (Standard Business‑Critical). | **Per‑CPU‑core per month** (or **per‑vCPU** on the underlying OpenShift nodes). | **$120 – $250 / CPU‑core / month** (depending on volume, contract length, and region). | For most customers who want predictable OPEX and the flexibility to scale engine cores up/down. |
| **Enterprise License Agreement (ELA) – “Embedded DataStage”** | A perpetual‑license model that is **embedded** in an overall IBM ELA covering the full CP4D suite. You purchase a capacity (core‑based) up‑front and receive a maintenance fee thereafter. | **Core‑based perpetual license** + **Annual Maintenance % (≈ 20 % of list price)**. | **$12 K – $20 K per core (one‑time)** + **$2 K – $4 K maintenance / year**. | Organizations that prefer CapEx, have long‑term, stable workloads, and already hold an IBM ELA. |
| **Pay‑As‑You‑Go (Consumption) – “DataStage on CP4D – Cloud‑Native”** | Consumption‑based billing that is metered by **engine‑hour** (or **job‑run** in some SaaS‑only offers). Useful for bursty or seasonal workloads. | **Engine‑hour** (rounded to the nearest minute) or **Job‑run**. | **$0.15 – $0.30 / engine‑hour**; **$0.04 – $0.07 / job‑run**. | For proof‑of‑concepts, short‑term pilots, or highly variable workloads. |
| **Add‑On Entitlement – “DataStage Advanced Features”** | Optional add‑ons such as **DataStage Enterprise Metadata Management**, **DataStage QualityStage**, or **DataStage Parallel Jobs** extensions. | Typically bundled per‑core or per‑job‑run. | **+ $30 – $70 / core / month** (or a flat **$5 K – $10 K** annual add‑on). | When you need extra governance, lineage, or data‑quality capabilities that are not part of the base engine. |
| **Support Level** | **Standard Business‑Critical (SBC)** is included in the subscription price. **Premium (24 × 7) Support** is an extra **≈ 15 %** of the license cost. | – | – | Choose Premium if you have strict SLAs or run mission‑critical batch pipelines. |
 
### 1. How the Cost Is Calculated in Practice  
 
1. **Determine the Engine Core Count** – Each DataStage engine pod can be allocated a configurable number of vCPU cores. The licensing aligns with the **total vCPU cores** you commit across all engine pods.  
2. **Apply the Chosen Billing Model** –  
   * **Subscription**: Multiply the core count by the monthly per‑core rate.  
   * **ELA**: Multiply the core count by the perpetual per‑core price, then add the annual maintenance percentage.  
   * **Pay‑As‑You‑Go**: Sum the engine‑hours recorded by CP4D’s usage collector for the billing period.  
3. **Add Optional Add‑Ons** – If you enable QualityStage, DataStage Enterprise Metadata, or other premium modules, their per‑core (or flat) fees are added on top of the base cost.  
4. **Apply Discount Tiers** – IBM typically offers volume‑based discounts:  
   * **1 – 9 cores** – List price.  
   * **10 – 49 cores** – 5 % discount.  
   * **50 + cores** – 10 %–15 % discount (negotiable).  
 
### 2. Sample Cost Calculation (Illustrative)
 
Assume you plan to run **12 vCPU cores** of DataStage on CP4D in a **subscription** model, with **Standard Business‑Critical support**, and you also need the **QualityStage** add‑on.
 
| Item | Qty | Unit Cost (USD) | Sub‑total (USD) |
|------|-----|-----------------|-----------------|
| DataStage core (subscription) | 12 | $180 / core / month | $2,160 |
| QualityStage add‑on (per core) | 12 | $45 / core / month | $540 |
| **Total Monthly** | – | – | **$2,700** |
| **Annual (12 months)** | – | – | **$32,400** |
 
If you instead purchased an **ELA** for the same 12 cores:
 
| Item | Qty | Unit Cost (USD) | Sub‑total (USD) |
|------|-----|-----------------|-----------------|
| DataStage perpetual core | 12 | $15,000 / core (one‑time) | $180,000 |
| Annual Maintenance (20 %) | – | $3,000 / core / year | $36,000 |
| QualityStage add‑on (perpetual) | 12 | $5,000 / core | $60,000 |
| **First‑Year Total** | – | – | **$276,000** |
| **Subsequent Years** | – | – | **$36,000** (maintenance) |
 
> **Note:** The numbers above are **representative only**; actual pricing varies by geography, contract length, IBM partner discounts, and any existing IBM Enterprise License Agreement you may hold.
 
### 3. Key Points to Communicate with IBM Sales
 
| **What to Ask** | **Why It Matters** |
|-----------------|--------------------|
| “What is the **per‑core subscription rate** for DataStage on CP4D in my region?” | Rates differ across North America, EMEA, APJ, and may include regional taxes. |
| “Do we qualify for **volume‑discount tiers** (10+ cores, 50+ cores)?” | A modest increase in core count can unlock a sizable discount. |
| “Can we combine DataStage with **DataStage Enterprise Metadata Management** under a single entitlement?” | Bundling can reduce the per‑core add‑on price. |
| “What is the **annual maintenance percentage** for an ELA?” | Some contracts negotiate down to 15 % or less. |
| “Is there a **multi‑year subscription discount** (e.g., 2‑year or 3‑year commitment)?” | Longer commitments often yield 5‑10 % savings. |
| “Do you provide a **price‑break‑out for Pay‑As‑You‑Go** usage (engine‑hours) for a seasonal project?” | If you anticipate low usage, consumption pricing may be cheaper. |
| “What are the **support level options** and their cost impact?” | Premium 24 × 7 support may be required for mission‑critical pipelines. |
 
### 4. Where to Obtain the Exact Numbers  
 
1. **IBM Cloud Pak Pricing Calculator** – IBM offers an online calculator where you can select **CP4D + DataStage** and input your core count and region.  
2. **IBM Business Partner / Sales Representative** – Request a **formal quote** that includes any applicable discounts, tax considerations, and renewal terms.  
3. **IBM Procurement Portal** – If your organization already has an **Enterprise License Agreement (ELA)**, the portal will list the **list price** and any **contract‑specific discount** you have negotiated.  
4. **IBM PartnerWorld** – Certified partners can generate **partner‑specific quotes** and may have **partner‑only pricing** for the same entitlement.  
 
### 5. Frequently Asked Questions (FAQ)
 
| **Question** | **Answer** |
|--------------|------------|
| **Do I need a separate license for the underlying OpenShift platform?** | **No.** The OpenShift license (RHEL/OKD) is a separate infrastructure cost and is not bundled with the DataStage CP4D subscription. |
| **Can I run DataStage on a mixed‑cloud (on‑prem + public) OpenShift environment?** | Yes. CP4D (and the DataStage operator) are cloud‑agnostic; you just need to ensure the same entitlement and core count are applied across the hybrid clusters. |
| **What happens if I exceed the purchased core count?** | The CP4D metering system will flag **over‑usage** and you will be billed for the excess at the **over‑age rate** (typically 10 % higher than the listed per‑core price). |
| **Is there a minimum commitment?** | For subscription licensing, the **minimum is 1 core** per month. For an ELA, the minimum is usually **5 cores** (subject to negotiation). |
| **Do I get a discount if I already have other CP4D services (e.g., Watson Studio, Data Virtualization)?** | IBM often offers **bundle discounts** when multiple CP4D services are procured together. Ask your account team for a **bundle‑pricing proposal**. |
 
---
 
## Bottom Line
 
- **DataStage on CP4D is priced per CPU core** (subscription) or per core (perpetual) **plus optional add‑ons**.  
- **OpenShift licensing is separate** and must be covered by your infrastructure budget, not the DataStage price.  
- **Exact pricing is only available through IBM sales channels** (pricing calculator, partner, or account team) and can be influenced by **core volume, contract length, region, and any existing IBM agreements**.  
 