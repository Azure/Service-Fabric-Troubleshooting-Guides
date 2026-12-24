# Windows Server 2022 Offer TSG Verification

Reviewed on December 6, 2026. The source TSG was not changed.

- Source revision: `0356f2ea5b079fd72f40380df9d58b595bc410c3`.
- Source SHA-256: `FA2DBD00CC92C542BC0891B3A6FF46E59206B46C9ED793CBA3A0B3D1F6B7EB76`.
- Environment: Windows, PowerShell 7.6.10, Az.Accounts 5.5.3, Az.Compute 10.3.0, Az.ServiceFabric 5.0.0, Az.ResourceGraph 1.2.1.
- Azure scope: owner-controlled Microsoft external lab subscription, matched against the tenant/subscription environment pair before writes. No customer environment was accessed.
- Raw evidence remains in local scratch storage. No credentials, subscription identifiers, or customer data are included in this record.

## Findings

1. **P1: Model completion is incorrectly described as instance completion.** [TSG:262](../Cluster/Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md#L262) says the offer-change command returns only after every instance is updated. In a real two-instance Uniform VMSS with `Manual` policy, it returned `Succeeded` in 11.45 seconds while both instances remained on `WindowsServer`, version `20348.5773.261025`, with `LatestModelApplied=False`. The model already used `windowsserver2022`. Qualify the wait statement by policy mode and retain explicit instance upgrades for Manual mode.
2. **P2: The no-failure statement is too absolute.** [TSG:23](../Cluster/Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md#L23) says no upgrade operation fails, while [TSG:16](../Cluster/Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md#L16) explicitly describes automatic upgrade failure with `PlatformImageNotFound`. Say that the absence of a newer resolvable version normally results in no scheduled upgrade; keep invalid or unavailable target failures as a separate signature. The core-SKU failure was not independently reproduced in this run.
3. **P2: Command coverage needs an orchestration-mode boundary.** [TSG:3](../Cluster/Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md#L3) addresses any VMSS, but the exercised instance-update procedure is Uniform. Current automatic-upgrade documentation describes Flexible support as preview with additional consistency, health-extension, and provisioning-data requirements. Explicitly scope the executable procedure to Uniform or provide a separately tested Flexible path. No Flexible VMSS was tested here.

## Command Coverage

All actionable command forms in the guide were exercised with lab placeholders substituted. Success below is scoped to the stated test, not certification of every deployment configuration.

| Command or example | Observed result |
| --- | --- |
| PowerShell fenced examples | All 13 blocks parsed; the placeholder assignments and command names were inventoried. |
| `Get-AzVmss` image-reference formatting | Returned the old offer and expected publisher/SKU/version on the plain lab. |
| Resource Graph query | Executed against the external subscription and identified two old-offer scale sets before migration. No changes were made to the other identified scale set. |
| `Get-AzServiceFabricManagedNodeType` image table | Returned real node-type image fields. |
| Old-offer `Get-AzVMImage` | Newest West US 2 version was `20348.5773.261025`. |
| New-offer `Get-AzVMImage` | Included `20348.5870.261110` and `20348.5873.261112`. |
| `Get-AzVMImageSku` | Listed all 14 replacement SKUs. |
| `az vm image list` exact offer/SKU filter | Returned only old-offer versions, matching the PowerShell listing. |
| `Get-AzVmss -OSUpgradeHistory` formatting | Worked both for empty plain-VMSS history and nonempty classic-cluster history. |
| `Stop-AzVmssRollingUpgrade` | An invocation without an active upgrade returned the expected HTTP 409 `OperationNotAllowed`. A separate review-owned classic-lab operation was then started, observed `RollingForward`, cancelled successfully, and verified `Cancelled`. |
| `dotnet --list-runtimes` on the old image | Listed `Microsoft.NETCore.App` and `Microsoft.AspNetCore.App` 6.0.48. |
| Runtime check after actual image replacement | The same command produced `CommandNotFoundException` on the rebuilt new-offer instance, as the TSG warns. |
| Upgrade-policy mode read | Worked; the plain lab originally used `Automatic`. `Manual` was temporarily selected for the model/instance discriminator. |
| `Update-AzVmss` with all four image fields | Actually changed the plain lab's offer. Manual-mode instances remained old until explicitly upgraded. |
| `Update-AzVmssInstance` for selected IDs | Applied the new image separately to instance 0 and instance 1. Each reached the new exact version and `LatestModelApplied=True`. |
| `Update-AzVmss -AsJob` | A bounded no-op job completed with a fresh isolated profile. An expired cached profile initially caused authentication failure; see the authentication note below. |
| `az vmss update --no-wait` | Accepted a no-op model write against the explicit external subscription. No new rollout timing was measured with this variant. |
| Managed-cluster `Import-Module`, object read, offer assignment, and `Set-AzServiceFabricManagedNodeType -InputObject -Verbose` | The provider accepted the object update and returned `Succeeded`. The node type already used the new offer, so this was a no-op, not a new migration. |
| Managed-node-type progress formatting | Returned `Succeeded`, the new offer, current SKU, and `latest`. |
| `Get-AzVmssVM` validation table | After real upgrades, both plain instances showed the new offer, exact version `20348.5873.261112`, and `LatestModelApplied=True`. |
| `az vmss get-instance-view --instance-id` | Reported guest `osVersion=10.0.20348.5873` while running. Before startup, the deallocated instance returned `osVersion=null`. |

## Claim Checks

- The publisher announcement confirms the replacement offer, same SKU names, lack of bundled .NET 6, and standalone-VM Windows Update distinction.
- The Service Fabric version page currently lists March 31, 2027 for Windows Server 2022 support.
- The live Advisor recommendation had impact `High`, `ScheduledForDeprecation`, and February 1, 2027 as its deprecation date. Its recommended alternative incorrectly referenced `MicrosoftWindowsServer:WindowsServer:2022-datacenter:latest`, exactly as the guide warns.
- The public MSRC API currently returned 651 distinct November-release Windows Server 2022 CVEs, with 30 Critical. Four named November CVEs mapped to KB5131090 and fixed build `10.0.20348.5870`. Brotli CVE-2026-111497 belongs to the October release but separately mapped to that same November fix. The guide's qualified "several hundred, 30 Critical" statement remains consistent.
- The .NET support policy confirms .NET 8 ended support on November 10, 2026.

## Limits

- A new three-node managed-primary offer migration was not performed. The managed command's parameter/object contract and live no-op acceptance were tested; node-by-node replacement and health throughout a new managed rollout remain unverified here.
- A full classic Silver/Gold offer-change walk and its multi-hour duration were not repeated. The classic lab was used for real upgrade-history and active-cancellation tests.
- `Rolling` policy, Flexible orchestration, pinned-version migration, and all 14 SKU migrations were not independently exercised. SKU availability was listed, not a deployment certification.
- The linked .NET installer scripts were reviewed, not executed. Their broad version comparison and missing installer-exit failure propagation match the warning already present in the guide. Their representative Hyper-V/Dev Box customer-readiness gate was not demonstrated. They must not be presented as customer-ready on the basis of this review.
- Subscription-specific Service Health advisory delivery, email recipients, portal UI rendering, and Advisor's eventual Completed transition were not revalidated. The immediate live Advisor evidence was checked.

## Final Lab State

At `2026-12-06T18:08:31Z`, both plain test instances were on `windowsserver2022:2022-datacenter:20348.5873.261112`, latest model applied, and deallocated. The original `Automatic` policy was restored. The migrated image was deliberately retained; the old image was not restored. The classic review-owned upgrade was `Cancelled`, and classic and managed cluster control-plane states were `Ready`. Existing cluster power states were preserved. No resources were deleted, and no exclusion tags or network permissions were added.

## Authentication And Learning

The shell's cached manually supplied `AccessToken` was expired. A new context name and an existing profile did not reliably repair it, including the `AsJob` worker. A fresh in-memory `AzureRmProfile`, explicitly populated from the already authenticated CLI account for the exact lab subscription, passed real synchronous and job checks. It was initialized again at execution-batch boundaries because later retained contexts could regress to the stale cached token. Tokens were never printed or written to evidence. No credential cache was cleared and the CLI default subscription was not changed. In a clean runspace the Az.Accounts module must be imported before constructing its profile type.

Verified, generalized knowledge entries:

- `azure-vmss-manual-image-model-update-not-instance-upgrade`
- `azure-powershell-stale-accesstoken-context-isolated-profile`

Both entries were read back and ranked first in realistic keyword and semantic searches. These are knowledge entries, not changes to agent rules or customer-script readiness claims.
