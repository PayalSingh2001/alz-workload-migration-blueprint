# ALZ Workload Migration & Onboarding Blueprint

![Azure](https://img.shields.io/badge/Azure-Workload_Landing_Zone-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Blueprint](https://img.shields.io/badge/Architecture-Migration_%26_Cutover-A78BFA?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)

Enterprise onboarding and migration blueprint for migrating on-premises systems into governed **Azure Workload Landing Zones (`Corp`, `Online`, `Local` / `A1`, `P1`, `A2`)** with **Compliant VM Templates**, **Site Recovery**, and **Hub-Spoke** connectivity.

## Migration & Cutover Flow

```mermaid
flowchart LR
    A["1. Assess & Classify (Corp / Online / Local)"] --> B["2. Provision Workload LZ (VNet Peering, Key Vault, Storage)"]
    B --> C["3. Replicate & Stage (Backup / Site Recovery Vault)"]
    C --> D["4. Cutover & UDR Enforcement (Azure Firewall)"]
    D --> E["5. Post-Migration Validation (DSC, Sentinel, Update Manager)"]
```

## Repository Structure

```text
alz-workload-migration-blueprint/
├── docs/
│   ├── decision-matrix.md
│   └── cutover-runbook.md
├── scripts/
│   └── validate-landing-zone.ps1
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

```powershell
.\scripts\validate-landing-zone.ps1 -SubscriptionId "<WORKLOAD_SUBSCRIPTION_ID>"
```
