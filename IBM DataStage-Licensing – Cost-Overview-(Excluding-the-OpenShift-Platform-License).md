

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
 