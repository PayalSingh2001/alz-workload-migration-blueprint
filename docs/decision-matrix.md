# Workload Landing Zone Decision Matrix

| Workload Archetype | Target Management Group | Subscription Type | Connectivity | Key Controls |
| :--- | :--- | :--- | :--- | :--- |
| **Internal Enterprise Apps** | `Workload landing zones / Corp` | Workload LZ A1 / A2 | Hub VNet Peering + ExpressRoute | Private Endpoints, UDRs to Azure Firewall, NSGs/ASGs |
| **Platform-Hosted Capabilities** | `Workload landing zones / Online` | Workload LZ P1 | Hub VNet Peering | Shared VM Image Management, Platform-Team APIs |
| **Experimental / PoC** | `Sandbox` | Sandbox 1 / 2 | Isolated (No Hub Peering) | Cost Management Budgets, Policy Assignment, Defender |
