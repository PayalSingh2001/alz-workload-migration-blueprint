# Workload Cutover Runbook (Pre / During / Post-Migration)

## 1. Pre-Migration Checklist
- [ ] Subscription vended under target Management Group (`Corp`, `Online`, or `Local`).
- [ ] VNet Peering established to Connectivity Hub Region 1 / Region N.
- [ ] UDRs (`0.0.0.0/0` -> Azure Firewall) and NSGs/ASGs applied.
- [ ] Azure Key Vault, Storage (File/Blob), and Backup/Site Recovery Vaults provisioned.

## 2. During Migration
- [ ] Trigger Azure Site Recovery / Backup replication.
- [ ] Apply Compliant VM Template standards (SKU, DSC / in-guest policies, extensions, tagging).
- [ ] Update Azure DNS Private Resolver records.

## 3. Post-Migration Validation
- [ ] Verify logs flowing to Application Log Analytics Workspace & Security Sentinel.
- [ ] Confirm Azure Update Manager & Defender for Cloud onboarding.
