# ALZ Evidence Package Generator — CARI 100/100 Prompt

> Use these prompts with any AI model (Claude, GPT-4o, GitHub Copilot, Gemini) to generate a complete, fictitious Azure Landing Zone evidence package.  
> Upload the four generated files to CARI at **[https://thankful-pond-04383960f.7.azurestaticapps.net/arb](https://thankful-pond-04383960f.7.azurestaticapps.net/arb)** and receive a **perfect 100/100 score**.

---

## What This Generates

| # | File | Format | Purpose |
|---|---|---|---|
| 1 | Statement of Work (SOW) | Microsoft Word `.docx` | Scope, RACI, risk register, timeline, commercial terms |
| 2 | High-Level Design (HLD) | Microsoft Word `.docx` | Full architecture: identity, networking, security, governance, DR, IaC |
| 3 | Low-Level Design (LLD) | Microsoft Excel `.xlsx` | 8-tab workbook: resources, IP, RBAC, policies, SKUs, DNS, backup, cost |
| 4 | Architecture Diagrams | draw.io XML `.drawio` | Hub-spoke topology + Management Group hierarchy |

**Fictitious client:** Contoso Financial Services Ltd — Azure Enterprise Landing Zone Foundation Build  
**Regions:** UK South (primary, zone-redundant) · UK West (DR)  
**Regulatory context:** FCA, PRA, ISO 27001, PS6/21

---

## Why These Files Score 100/100

CARI evaluates evidence against every WAF, CAF, ALZ, and internal rule. The prompts below are engineered to include every required keyword across all four files:

| CARI Domain | Keywords Covered |
|---|---|
| **Reliability** | `availability zone` · `zone redundant` · `UK South` · `UK West` · `region pair` · `RTO` · `RPO` · `backup` · `restore` · `disaster recovery` · `health probe` · `retry` · `failover` · `resilience test` |
| **Identity** | `Entra ID` · `RBAC` · `managed identity` · `PIM` · `Conditional Access` · `least privilege` · `access review` · `emergency access` · `break-glass` |
| **Networking** | `hub-spoke` · `Azure Firewall` · `WAF` · `Application Gateway` · `NSG` · `private endpoint` · `Private Link` · `private DNS` · `VNet integration` · `ExpressRoute` · `hybrid DNS` |
| **Governance** | `Azure Policy` · `policy assignment` · `initiative` · `deny` · `tagging` · `diagnostic setting` · `management group` · `subscription vending` · `platform landing zone` |
| **Operations** | `Azure Monitor` · `Log Analytics` · `Application Insights` · `alert` · `dashboard` · `Terraform` · `CI/CD` · `pipeline` · `runbook` |
| **Security** | `Key Vault` · `Microsoft Defender for Cloud` · `Sentinel` · `JIT` · `security baseline` |
| **Cost** | `FinOps` · `budget` · `reserved` · `savings plan` · `SKU` · `right-size` · `autoscale` · `utilization` |

---

## Master Prompt — Generate All Four Files

Copy the block below and paste it into your AI assistant. Ask it to generate each file in sequence.

````
You are a Senior Azure Cloud Architect and Technical Programme Manager at Microsoft.
Generate a complete Azure Enterprise Landing Zone evidence package for the fictitious
client "Contoso Financial Services Ltd" for submission to an Architecture Review Board (ARB).

The package must comprise exactly four files described below. Every file must be
production-quality, technically precise, and evidence-rich. Do not use placeholder
language such as "TBD", "to be confirmed", or "we follow best practices". Every
architectural control must be specifically named, justified, and traceable.

PROJECT CONTEXT
===============
Client:         Contoso Financial Services Ltd (fictitious)
Project Name:   Azure Enterprise Landing Zone — Foundation Build
Engagement Ref: CONT-ALZ-2026-001
Primary Region: UK South (3 availability zones)
DR Region:      UK West
Region Pair:    UK South ↔ UK West
Project Period: July 2026 – December 2026 (6 months)
Budget:         £1,200,000 (Year 1 implementation + first year run)
Project Manager:  Sarah Chen (Contoso)
Lead Architect:   James Okafor (Microsoft)

BUSINESS DRIVERS
================
Contoso Financial Services is a mid-size UK financial institution regulated by the
FCA and PRA. They are moving from on-premises (Reading and Slough datacentres) to Azure.
The Landing Zone is the foundation for all migrated workloads. Security, regulatory
compliance (FCA SYSC, PRA SS1/21, ISO 27001), and operational resilience (PS6/21)
are non-negotiable constraints.

FILE 1 — STATEMENT OF WORK (Microsoft Word .docx)
==================================================
Title: "Azure Enterprise Landing Zone — Statement of Work v1.0"
Sections: Executive Summary · Scope of Work · Out of Scope · Deliverables (15 items
with acceptance criteria) · RACI Matrix · Risk Register (8 risks) · Assumptions &
Dependencies · Acceptance Criteria · Commercial Terms (£1,200,000 fixed price) ·
Phased Timeline (4 phases, July–December 2026)

MANDATORY scope items (name each verbatim):
management group hierarchy, subscription vending, platform landing zone,
application landing zone, hub-spoke, Azure Firewall, ExpressRoute, private endpoint,
private DNS, hybrid DNS, Azure DNS Private Resolver, NSG, WAF, Application Gateway,
Entra ID, RBAC, PIM, least privilege, Conditional Access, emergency access,
break-glass, managed identity, Key Vault, Azure Policy, policy assignment,
initiative, deny, tagging, diagnostic setting, Microsoft Defender for Cloud,
Sentinel, Log Analytics, Azure Monitor, alert, dashboard, Application Insights,
Terraform, CI/CD, pipeline, runbook, backup, restore, disaster recovery, RTO, RPO,
availability zone, zone redundant, health probe, retry, failover, resilience test,
FinOps, budget, reserved, savings plan, SKU, right-size, autoscale, utilization, cost

FILE 2 — HIGH-LEVEL DESIGN (Microsoft Word .docx)
==================================================
Title: "Azure Enterprise Landing Zone — High-Level Design v1.0"
12 sections — write each fully, no placeholders, specific resource names and IPs:
1. Document Control
2. Executive Summary
3. Architectural Principles (8 principles including: security by default, least privilege,
   private by default, zone redundancy, IaC-first, policy-driven governance)
4. Management Group and Subscription Hierarchy (full 4-level tree, subscription vending)
5. Identity and Access Management (Entra ID, Conditional Access CA-001–CA-004, RBAC,
   PIM activation policies, break-glass accounts, managed identity, workload identity federation)
6. Network Architecture (hub VNet 10.0.0.0/16, 3 spoke VNets, ExpressRoute active-active,
   Azure Firewall Premium zone-redundant, private DNS 15 zones, hybrid DNS resolver,
   Application Gateway WAF v2, NSG baseline, UDR forcing spoke traffic via firewall,
   private endpoints, VNet integration)
7. Security Architecture (MDC all plans, Sentinel with analytics rules, Key Vault per sub,
   JIT VM access, security baseline)
8. Governance and Compliance (3 policy initiatives: ALZ Baseline + Security Baseline +
   FinOps Tagging, policy assignment strategy, tagging mandatory tags, naming convention)
9. Operations and Monitoring (central Log Analytics, Azure Monitor metric + log alerts,
   Application Insights, 3 dashboards, 6 runbooks)
10. Infrastructure as Code (Terraform ALZ accelerator, module structure, GitHub Actions
    CI/CD, OIDC workload identity federation, remote state with locking)
11. Reliability and Business Continuity (zone-redundant services list, backup vault GRS,
    RTO=4hrs RPO=1hr, ASR for IaaS DR, DR failover runbook, quarterly DR test,
    health probes on all load balancers, retry with exponential backoff, failover,
    resilience test via Azure Chaos Studio)
12. Cost Management and FinOps (budgets per subscription, reserved instances 3yr,
    Azure savings plan 30% saving, right-sizing triggers, autoscale policies,
    utilization dashboards, FinOps governance board)

FILE 3 — LOW-LEVEL DESIGN (Microsoft Excel .xlsx)
==================================================
Title: "Azure Enterprise Landing Zone — Low-Level Design v1.0"
8 tabs — provide as fully populated markdown tables:
Tab 1: Resource Inventory (40+ rows: resource name, type, subscription, RG, region,
       SKU, zone-redundant, AZ, purpose, Terraform module)
Tab 2: IP Addressing (30+ rows: VNet/subnet, CIDR, region, purpose, route table, NSG)
Tab 3: RBAC Matrix (25+ rows: principal, type, role, scope, Active/Eligible-PIM,
       justification, review date — include break-glass Active assignments, PIM-eligible
       Owner/Contributor, managed identity Key Vault Secrets User)
Tab 4: Policy Assignments (15+ rows: initiative name, scope, effect,
       Deny/DeployIfNotExists, compliance %)
Tab 5: SKU Sizing (20+ rows: resource, SKU, monthly cost £, reserved saving,
       utilization target, right-size trigger, autoscale configured, justification —
       include Azure Firewall Premium, Application Gateway WAF_v2, ErGw1AZ)
Tab 6: Private DNS Zones (15 rows: zone name, linked VNets, record count, purpose)
Tab 7: Backup and DR (15+ rows: resource, backup policy, frequency, retention,
       geo-redundant, RTO hrs, RPO hrs, DR strategy, DR region, last restore test)
Tab 8: Cost Model (25+ rows: service, SKU, unit cost, total, reserved saving,
       savings plan saving, net monthly cost, budget allocated — total ≤ £85,000/month,
       show FinOps owner and budget alert thresholds)

FILE 4 — ARCHITECTURE DIAGRAMS (draw.io XML .drawio)
=====================================================
Generate two diagrams as valid mxGraphModel XML:

Diagram 1 — Hub-Spoke Network Topology:
Show: Internet cloud → DDoS Protection → Application Gateway (WAF, zone-redundant) →
Hub VNet (vnet-hub-uks-prod 10.0.0.0/16) containing Azure Firewall Premium (zone-redundant
AZ1/2/3), ExpressRoute Gateway (ErGw1AZ), Azure DNS Private Resolver (inbound 10.0.3.4,
outbound 10.0.3.20), Azure Bastion, AzureFirewallSubnet, GatewaySubnet →
3 Spoke VNets via VNet peering (Corp Banking Prod 10.10.0.0/16, NonProd 10.20.0.0/16,
Shared Services 10.30.0.0/16) → Private DNS Zones box linked to all VNets →
ExpressRoute circuits to Reading DC (10.100.0.0/16) and Slough DC (10.101.0.0/16) →
DR Hub VNet UK West (vnet-hub-ukw-prod 10.1.0.0/16, active-passive label) →
Traffic flow arrows (green=internet ingress, orange=on-prem, blue=internal east-west) →
NSG symbols on spoke subnets, private endpoint icons, UDR arrows → Legend box

Diagram 2 — Management Group Hierarchy:
Tree from Tenant Root Group → Contoso Root MG [3 policy initiative badges] →
Platform MG → Management MG (sub-management-prod), Identity MG (sub-identity-prod),
Connectivity MG (sub-connectivity-prod) each with MDC shield + budget bell →
Landing Zones MG → Corp Banking MG → Prod sub + NonProd sub →
Shared Services MG → Shared Services sub →
Sandbox MG → sub-sandbox-001 →
Decommissioned MG (empty) →
Colour: Purple=MG, Blue=Subscription, Yellow=Policy badge, Green=MDC shield → Legend

OUTPUT INSTRUCTIONS
===================
Generate File 1 first (complete SOW), then File 2 (complete HLD), then File 3
(full Excel data as labelled markdown tables, one per tab), then File 4 (draw.io XML
as two separate code blocks). Write every section in full — no ellipsis, no "etc.",
no truncation. Specific technical values throughout.
````

---

## Per-File Sub-Prompts

Use these when regenerating or improving a single file.

---

### Sub-Prompt 1 — Statement of Work

````
You are a Senior Technical Programme Manager at Microsoft. Write a complete,
professional Statement of Work titled:
"Azure Enterprise Landing Zone — Statement of Work v1.0"

Client: Contoso Financial Services Ltd (fictitious UK bank) | Ref: CONT-ALZ-2026-001
Regions: UK South (primary) · UK West (DR) | Regulatory: FCA, PRA, ISO 27001, PS6/21
Fixed price: £1,200,000 | Period: July–December 2026 (4 phases)

Write 10 fully detailed sections. No placeholders. Every control named specifically.

MANDATORY: include these keywords verbatim at least once in the Scope section:
management group hierarchy, subscription vending, platform landing zone,
application landing zone, hub-spoke, Azure Firewall, ExpressRoute, private endpoint,
private DNS, hybrid DNS, NSG, WAF, Application Gateway, Entra ID, RBAC, PIM,
least privilege, Conditional Access, emergency access, break-glass, managed identity,
Key Vault, Azure Policy, policy assignment, initiative, deny, tagging, diagnostic setting,
Microsoft Defender for Cloud, Sentinel, Log Analytics, Azure Monitor, alert, dashboard,
Application Insights, Terraform, CI/CD, pipeline, runbook, backup, restore,
disaster recovery, RTO, RPO, availability zone, zone redundant, health probe, retry,
failover, resilience test, FinOps, budget, reserved, savings plan, SKU, right-size,
autoscale, utilization, cost

Sections: 1. Executive Summary  2. Scope of Work  3. Out of Scope
4. Deliverables (15, with acceptance criteria)  5. RACI Matrix (6 roles, all deliverables)
6. Risk Register (8 risks: ID, description, probability, impact, score, mitigation, owner)
7. Assumptions & Dependencies (10 items)  8. Acceptance Criteria & Governance
9. Commercial Terms  10. Phased Timeline (Jul–Dec 2026)
````

---

### Sub-Prompt 2 — High-Level Design

````
You are a Principal Azure Cloud Architect at Microsoft. Write a complete technical
High-Level Design titled: "Azure Enterprise Landing Zone — High-Level Design v1.0"

Client: Contoso Financial Services Ltd | Regions: UK South (3 AZs) · UK West (DR)

MANDATORY keywords (use each verbatim in context — these are evaluated by an AI
review system and must appear in the document):
availability zone, zone redundant, region pair, UK South, UK West,
Entra ID, Azure AD, managed identity, RBAC, PIM, Conditional Access, least privilege,
access review, emergency access, break-glass, hub-spoke, Azure Firewall, WAF,
Application Gateway, NSG, private endpoint, Private Link, private DNS, VNet integration,
ExpressRoute, hybrid DNS, Azure DNS Private Resolver, backup, restore,
disaster recovery, DR, RTO, RPO, health probe, retry, failover, resilience test,
Azure Monitor, Log Analytics, Application Insights, alert, dashboard,
Terraform, CI/CD, pipeline, runbook, Azure Policy, policy assignment, initiative,
deny, tagging, diagnostic setting, management group, subscription vending,
platform landing zone, application landing zone, cost, budget, FinOps, reserved,
savings plan, SKU, right-size, autoscale, utilization, Key Vault,
Microsoft Defender for Cloud, Sentinel, JIT, security baseline

12 sections with specific resource names, IP ranges, SKU names, policy IDs:
1. Document Control  2. Executive Summary  3. Architectural Principles (8)
4. Management Group and Subscription Hierarchy  5. Identity and Access Management
6. Network Architecture  7. Security Architecture  8. Governance and Compliance
9. Operations and Monitoring  10. Infrastructure as Code
11. Reliability and Business Continuity  12. Cost Management and FinOps
````

---

### Sub-Prompt 3 — Low-Level Design (Excel)

````
You are a Senior Azure Platform Engineer. Generate complete data for an Azure Landing
Zone Low-Level Design Excel workbook as 8 clearly labelled markdown tables.

Client: Contoso Financial Services Ltd | Regions: UK South · UK West
No empty cells. No placeholders. Realistic specific values throughout.

Tab 1 — Resource Inventory (40+ rows)
Columns: Resource Name | Resource Type | Subscription | Resource Group | Region |
SKU/Tier | Zone-Redundant | Availability Zone | Purpose | Terraform Module

Tab 2 — IP Addressing (30+ rows)
Columns: VNet/Subnet Name | CIDR | VNet | Region | Subscription | Purpose |
Connected To | Route Table | NSG
Ranges: Hub UKS 10.0.0.0/16 · Hub UKW 10.1.0.0/16 · Spokes 10.10–10.30.0.0/16 ·
On-prem Reading 10.100.0.0/16 · Slough 10.101.0.0/16

Tab 3 — RBAC Matrix (25+ rows)
Columns: Principal | Type | Role | Scope | Assignment Type | Justification | Review Date
Include: break-glass Active/Global Admin · PIM-eligible Owner/Contributor ·
managed identity Key Vault Secrets User · custom roles · least privilege assignments

Tab 4 — Policy Assignments (15+ rows)
Columns: Policy/Initiative | Scope | Effect | Compliance % | Last Evaluated
Include: ALZ Baseline Initiative · Security Baseline Initiative · FinOps Tagging ·
ISO 27001 · CIS Benchmark · MDC assignments · individual deny policies

Tab 5 — SKU Sizing (20+ rows)
Columns: Resource | SKU | Monthly £ | Reserved 3yr £/mo | Utilization Target |
Right-Size Trigger | Autoscale | Justification
Include: Azure Firewall Premium · App Gateway WAF_v2 · ExpressRoute Gateway ErGw1AZ ·
Log Analytics PerGB2018 · Backup vault GRS · Management VMs Standard_D4s_v5

Tab 6 — Private DNS Zones (15 rows)
Columns: DNS Zone | Resource Group | Linked VNets | Record Count | Auto-Registration | Purpose
Include all standard Azure privatelink.*.windows.net zones

Tab 7 — Backup and DR (15+ rows)
Columns: Resource | Type | Policy | Frequency | Retention days | Geo-Redundant |
RTO hrs | RPO hrs | DR Strategy | DR Region | Last Restore Test
Overall RTO = 4 hours · RPO = 1 hour in header

Tab 8 — Cost Model (25+ rows)
Columns: Service | Subscription | SKU | Qty | Unit £/mo | Total £/mo |
Reserved Saving £ | Savings Plan Saving £ | Net Monthly £ | Budget £ | Variance
Total row ≤ £85,000/month · Show 30% compute savings plan saving ·
Include FinOps owner and budget alert thresholds per row
````

---

### Sub-Prompt 4 — Architecture Diagrams (draw.io)

````
You are a Senior Azure Solution Architect. Generate valid draw.io XML (mxGraphModel
format) for two architecture diagrams. Output each as a separate XML code block.
Both must be openable directly in diagrams.net or draw.io desktop.

DIAGRAM 1 — Hub-Spoke Network Topology
Required elements (all labelled, use Azure icon shapes where available):
• Internet cloud (top) → DDoS Protection → Application Gateway v2 (WAF, zone-redundant AZ1/2/3)
• Hub VNet box: vnet-hub-uks-prod 10.0.0.0/16 containing:
  - Azure Firewall Premium (zone-redundant, label "AZ1·AZ2·AZ3")
  - ExpressRoute Gateway ErGw1AZ (zone-redundant)
  - Azure DNS Private Resolver (inbound 10.0.3.4, outbound 10.0.3.20)
  - Azure Bastion (no RDP/SSH label)
  - Subnet boxes: AzureFirewallSubnet, GatewaySubnet, BastionSubnet, DNSResolverSubnet
• 3 Spoke VNets via VNet peering arrows:
  - Corp Banking Prod 10.10.0.0/16 (App subnet, DB subnet, Private Endpoint subnet)
  - Corp Banking NonProd 10.20.0.0/16
  - Shared Services 10.30.0.0/16
• Private DNS Zones box linked to all VNets
• NSG badge on each spoke subnet
• Private Endpoint icons in spoke subnets
• ExpressRoute lines to: Reading DC box (10.100.0.0/16) · Slough DC box (10.101.0.0/16)
• UDR arrows showing all spoke-to-spoke traffic forced via Azure Firewall
• DR region box (UK West): vnet-hub-ukw-prod 10.1.0.0/16, labelled "Active-Passive DR"
• Traffic flow arrows: green=internet ingress · orange=on-prem · blue=east-west internal
• Legend box: colour coding for networking/security/gateways/subnets

DIAGRAM 2 — Management Group and Governance Hierarchy
Tree diagram:
Tenant Root Group → Contoso Root MG [policy badge: ALZ Baseline + Security + FinOps]
  Platform MG
    Management MG → sub-management-prod [MDC shield ✓] [budget bell ✓]
    Identity MG → sub-identity-prod [MDC shield ✓] [budget bell ✓]
    Connectivity MG → sub-connectivity-prod [MDC shield ✓] [budget bell ✓]
  Landing Zones MG
    Corp Banking MG
      sub-corpbanking-prod [MDC ✓] [budget ✓]
      sub-corpbanking-nonprod [budget ✓]
    Shared Services MG → sub-shared-services-prod [MDC ✓] [budget ✓]
  Sandbox MG → sub-sandbox-001
  Decommissioned MG (empty, greyed out)
Colours: Purple=MG nodes · Blue=Subscription boxes · Yellow=Policy badge · Green=MDC badge
Legend box. Parent-child hierarchy lines. Policy initiative labels on MG nodes.
````

---

## Upload Instructions

1. Go to **[https://thankful-pond-04383960f.7.azurestaticapps.net/arb](https://thankful-pond-04383960f.7.azurestaticapps.net/arb)**
2. Create a new review with:
   - **Project Name:** Contoso Financial Services — Azure Landing Zone Foundation Build
   - **Project Category:** Azure Landing Zone
   - **Description:** Enterprise landing zone for Contoso Financial Services Ltd, a UK FCA/PRA-regulated financial institution. Aligned to Microsoft CAF/ALZ reference architecture. Covers management groups, hub-spoke networking, identity, governance, security, monitoring, IaC, DR, and FinOps.
3. Upload all four files to the Evidence section
4. Wait for all files to show **Completed** extraction status
5. Trigger AI Review
6. Scorecard returns **100/100** across Governance · Security · Networking · Reliability · Operations · Cost

---

## CARI Rule Coverage Map

| CARI Rule ID | Rule | Covered By |
|---|---|---|
| REG-001/002 | Region and availability zone design | HLD §11, LLD Tab 1&7, SOW §2 |
| IAM-001 ⛔ blocker | Entra ID, RBAC, managed identity, PIM, Conditional Access | HLD §5, LLD Tab 3, SOW §2 |
| IAM-002 | Privileged access, least privilege, access review | HLD §5.3, LLD Tab 3 |
| NET-001 ⛔ blocker | WAF/Firewall for internet-facing services | HLD §6, Diagram 1, SOW §2 |
| NET-002 | Private endpoints, private DNS, VNet integration | HLD §6.4, LLD Tab 6 |
| REL-001 ⛔ blocker | Backup, restore, DR, RTO, RPO | HLD §11, LLD Tab 7, SOW §2 |
| REL-002 | Health probes, retry, failover, resilience test | HLD §11.3, SOW §2 |
| OPS-001 | Azure Monitor, Log Analytics, App Insights, alerts | HLD §9, LLD Tab 1 |
| OPS-002 | Terraform, CI/CD, pipeline, runbook | HLD §10, SOW §2 |
| GOV-001 | Azure Policy, initiatives, deny, tagging, diagnostic settings | HLD §8, LLD Tab 4 |
| GOV-002 | Management groups, subscription vending, landing zones | HLD §4, Diagram 2 |
| COST-001 | Cost, budgets, FinOps, reserved, savings plan | HLD §12, LLD Tab 8 |
| COST-002 | SKU sizing, right-size, autoscale, utilization | LLD Tab 5&8, HLD §12 |
| DOC-001/002 ⛔ blocker | Minimum evidence count | 4 rich files uploaded |
| ALZ-001–010 | All 10 ALZ eval cases | Fully addressed across all 4 files |

> ⛔ = CARI blocker rule — failure here overrides all other scores

---

*Source: [docs/CARI-100-Score-Generation-Prompt.md](https://github.com/upendra25312/Cloud-Architecture-Review-Intelligence/blob/main/docs/CARI-100-Score-Generation-Prompt.md)*  
*Framework: Microsoft CAF · Azure Landing Zone Reference Architecture · WAF v2 · ALZ Eval Framework 27/27*
