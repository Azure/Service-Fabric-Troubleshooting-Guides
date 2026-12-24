# Windows Server 2022 scale sets stop receiving OS image upgrades

Use this TSG for any Azure virtual machine scale set that runs a Windows Server 2022 Azure Marketplace image from the `WindowsServer` offer and no longer receives new OS builds. This includes Service Fabric cluster node types (classic and managed), but the cause is not specific to Service Fabric. The commands in this guide are for scale sets in **Uniform** orchestration mode; Flexible orchestration has different upgrade requirements and was not tested. Scale sets with automatic OS image upgrade enabled see it first; every scale set on that offer is affected. See [Scale sets without automatic OS image upgrade](#scale-sets-without-automatic-os-image-upgrade).

> [!WARNING]
> The mitigation applies a different OS image, which replaces the OS disk of every instance and can cause downtime or data loss. Resolve application runtime dependencies, protect required data, and review the upgrade policy before you change anything. Service Fabric managed clusters use a separate procedure.

If OS image upgrades succeed but software installed after provisioning is missing security updates, see [Automatic OS Image Upgrade may leave customer-installed software unpatched](./Automatic%20OS%20Image%20Upgrade%20may%20leave%20customer-installed%20software%20unpatched.md).

## Symptoms

- Instances remain on OS build `20348.5773` although `20348.5870` (November 10, 2026) and later builds have been released.
- A vulnerability scanner reports the November 2026 or a later Windows security update as missing.
- A manual OS rolling upgrade runs for a long time without output, and its target is the version already installed.
- An Azure CLI listing of image versions for the old offer appears to include the newer builds. It does not; see [Azure CLI matches partial names](#azure-cli-matches-partial-names).
- Setting the image version to a newer build on the old offer fails with `PlatformImageNotFound`: `The platform image 'MicrosoftWindowsServer:WindowsServer:2022-datacenter:20348.5870.261110' is not available.`
- On the `2022-datacenter-core` SKU, automatic OS image upgrade has been seen to fail with the same `PlatformImageNotFound` error for a November 2026 version on the old offer. It appears as a failed entry in the OS upgrade history.
- Azure Advisor lists the scale set under the reliability recommendation **Upgrade your VMSS to alternative image SKU**. See [Azure Advisor](#azure-advisor).
- The scale set, the activity log and, for Service Fabric, the cluster may show no error related to the missing update.

## Cause

The Windows Server 2022 Marketplace images that include .NET 6 (image offer `WindowsServer`) were retired and replaced by a new offer, `windowsserver2022`, with the same SKU names. See [Incoming Changes for Window Server 2022 Marketplace Image Users](https://techcommunity.microsoft.com/blog/azurecompute/incoming-changes-for-window-server-2022-marketplace-image-users/4262423). The retired images receive no new versions once deprecation begins. As listed on December 1, 2026, the newest Windows Server 2022 version on the old offer is `20348.5773.261025`; use the commands below to check your region.

[Automatic OS image upgrade](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade) only moves a scale set to newer versions within its configured publisher, offer and SKU. If no newer version exists for the configured image reference, normally no upgrade is scheduled and the scale set is reported as up to date, with no error. An upgrade that targets a version that does not exist on the configured offer does fail, with `PlatformImageNotFound`; see [Symptoms](#symptoms).

| Date | What happens |
| --- | --- |
| June 9, 2026 | Announced start of deprecation for the old images |
| October 2026 | Newest Windows Server 2022 version on the old offer |
| November 10, 2026 | First security build available only on the new offer |
| Early 2027 | New deployments, scale-out and reimage using the old images are blocked |
| March 31, 2027 | [Service Fabric support for Windows Server 2022](https://learn.microsoft.com/azure/service-fabric/service-fabric-versions) ends |

The update is not delayed on the old offer. Other Windows Server versions on that offer received their November 2026 builds.

Not affected: Windows Server 2016, 2019 and 2025 SKUs on the `WindowsServer` offer, and scale sets already on `windowsserver2022`. Standalone virtual machines keep receiving in-guest updates through Windows Update. Operations that create an OS disk from a retired image, such as reimage or creating a new VM, are blocked after enforcement; this is different from the **Redeploy** operation on an existing VM.

### Scale sets without automatic OS image upgrade

The retired offer affects a scale set whether or not automatic OS image upgrade is enabled. Only the way you notice differs.

| Configuration | What happens on the old offer |
| --- | --- |
| Automatic OS image upgrade enabled | No new upgrade is scheduled after the October 2026 build. |
| `version: latest`, automatic OS image upgrade disabled | Nothing changes on its own. A manual OS upgrade, a reimage, or a scale-out resolves `latest` to `20348.5773.261025`, so new and reimaged instances come up on the October 2026 build. |
| Pinned image version | You cannot pin a newer version, because none exists on the old offer. |
| All of the above | In early 2027, scale-out, reimage and new deployments that use the old images are blocked. |

Instances that are patched in-guest by Windows Update keep receiving updates while they run, but every reimaged or newly added instance starts from the October 2026 build. Service Fabric nodes that rely on OS image upgrades are not patched in-guest.

Creating or scaling a scale set on the old offer already returns this warning: `This image MicrosoftWindowsServer:WindowsServer:2022-datacenter:latest is scheduled for deprecation and will be blocked after February 01, 2027.`

The mitigation is the same in every case: change the offer to `windowsserver2022`.

### Notification

Subscriptions that used the retired images when the retirement was announced were notified through Azure Service Health. Follow the scope and dates in the advisory for your subscription.

| | |
| --- | --- |
| Tracking ID | **8PJS-_48** |
| Title | Deprecation notice: Migrate to new Microsoft Marketplace Windows Server 2022 images by 9 June 2026 |
| Published | March 19, 2026; last updated May 28, 2026 |
| Where to find it | Azure portal > **Service Health** > **Health advisories** |
| Also sent as | Email to subscription Owner and Account Admin roles |

If nobody on your team saw it, check who holds those roles on the subscription. To notify more people of future advisories, create a Service Health alert with an action group.

The advisory is listed only in the subscriptions it was sent to. A subscription that first deployed the old images after the advisory was last updated may not have it: Service Health does not list it, and a lookup by tracking ID returns `TrackingIdNotFound`. That does not mean the subscription is unaffected. Use Azure Advisor or the image reference check below instead.

#### Azure Advisor

Azure Advisor flags each scale set that runs the old images, including scale sets created after the advisory. Allow up to a day for a new scale set to appear.

In the Azure portal, open **Advisor** > **Reliability** and select **Upgrade your VMSS to alternative image SKU** (impact **High**). **Impacted resources** lists each scale set with its image publisher, offer, SKU and version, the status `ScheduledForDeprecation` and the deprecation date. The recommendation does not show the Service Health tracking ID.

> [!IMPORTANT]
> The recommendation identifies the affected scale sets, but its remediation text does not fit this retirement. As seen in December 2026, the title asks for a different SKU, and **Recommended Alternative** points to the latest version of the same image, `MicrosoftWindowsServer:WindowsServer:2022-datacenter:latest`, which is the October 2026 build. Keep the SKU name and change the offer to `windowsserver2022` as described in [Mitigation](#mitigation).

After the offer is changed, Advisor can take up to a day to move the scale set to **Completed**.

## Confirm that this TSG applies

The commands in this TSG use Azure PowerShell. Run them in a session that is signed in to the tenant and subscription of the scale set, and replace every placeholder. They use these variables:

```powershell
$resourceGroupName = '<resource group name>'
$scaleSetName = '<scale set name>'   # for a Service Fabric classic cluster, the node type name
$location = '<region>'
```

Check the image reference of the scale set.

```powershell
(Get-AzVmss -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName).VirtualMachineProfile.StorageProfile.ImageReference |
    Format-List Publisher, Offer, Sku, Version
```

```text
Publisher : MicrosoftWindowsServer
Offer     : WindowsServer
Sku       : 2022-datacenter
Version   : latest
```

This TSG applies if `Publisher` is `MicrosoftWindowsServer`, `Offer` is `WindowsServer` and `Sku` starts with `2022-`.

In the Azure portal, open the scale set and select **Settings** > **Operating system**. **Image reference** shows the publisher, offer, SKU and version. This page shows no deprecation warning for the old offer; Azure Advisor does, see [Azure Advisor](#azure-advisor).

To find every affected scale set in your subscriptions, run this query in Azure Resource Graph Explorer:

```kusto
resources
| where type =~ 'microsoft.compute/virtualmachinescalesets'
| extend img = properties.virtualMachineProfile.storageProfile.imageReference
| where img.publisher =~ 'MicrosoftWindowsServer' and img.offer =~ 'WindowsServer' and img.sku startswith '2022-'
| project subscriptionId, resourceGroup, name, location, sku = tostring(img.sku)
```

### Check a Service Fabric managed cluster

For a managed cluster, check the node type resource, not the backing scale set. A node type with `VMImageOffer` `WindowsServer` and a `2022-*` `VMImageSku` uses the retired images, and automatic OS image upgrade (`enableAutoOSUpgrade`) has no newer version to apply.

```powershell
Get-AzServiceFabricManagedNodeType -ResourceGroupName $resourceGroupName -ClusterName '<cluster name>' |
    Format-Table Name, VMImagePublisher, VMImageOffer, VMImageSku, VMImageVersion
```

```text
Name VMImagePublisher       VMImageOffer  VMImageSku      VMImageVersion
---- ----------------       ------------  ----------      --------------
nt1  MicrosoftWindowsServer WindowsServer 2022-Datacenter latest
```

### List available image versions by offer

Use your own SKU in place of `2022-datacenter`.

```powershell
Get-AzVMImage -Location $location -PublisherName 'MicrosoftWindowsServer' -Offer 'WindowsServer' -Skus '2022-datacenter' |
    Select-Object -ExpandProperty Version
```

```text
20348.5622.260906
20348.5761.261013
20348.5773.261025
```

```powershell
Get-AzVMImage -Location $location -PublisherName 'MicrosoftWindowsServer' -Offer 'windowsserver2022' -Skus '2022-datacenter' |
    Select-Object -ExpandProperty Version
```

```text
20348.5773.261025
20348.5870.261110
20348.5873.261112
```

To list the SKUs on the new offer, which have the same names as on the old offer:

```powershell
Get-AzVMImageSku -Location $location -PublisherName 'MicrosoftWindowsServer' -Offer 'windowsserver2022' |
    Select-Object -ExpandProperty Skus
```

#### Azure CLI matches partial names

In `az vm image list`, the `--publisher`, `--offer` and `--sku` values match partial names. A listing for `--offer WindowsServer --sku 2022-datacenter` therefore also returns versions from the `windowsserver2022` offer and from SKUs such as `2022-datacenter-core`, which makes the newer builds look available on the old offer. Filter on the exact offer and SKU:

```azurecli
az vm image list --location <region> --publisher MicrosoftWindowsServer --offer WindowsServer --sku 2022-datacenter --all --query "[?offer=='WindowsServer' && sku=='2022-datacenter'].version" --output tsv
```

The `Get-AzVMImage` commands above match exact names and do not need a filter.

> [!NOTE]
> **Choose the correct path before continuing.** The upgrade history, cancellation, offer change and instance validation commands that use `Get-AzVmss`, `Update-AzVmss` and `Get-AzVmssVM` are for scale sets you manage directly and for Service Fabric classic node types. For a Service Fabric managed cluster, skip them and use [Change the offer on a Service Fabric managed cluster](#change-the-offer-on-a-service-fabric-managed-cluster). Do not modify its backing scale set.

### If you started a manual rolling upgrade

The OS upgrade history shows a target equal to the installed version and no error.

```powershell
Get-AzVmss -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName -OSUpgradeHistory |
    Select-Object -ExpandProperty Properties |
    Format-List StartedBy, @{n = 'Status'; e = { $_.RunningStatus.Code } }, @{n = 'TargetOffer'; e = { $_.TargetImageReference.Offer } }, @{n = 'TargetVersion'; e = { $_.TargetImageReference.Version } }
```

```text
StartedBy     : User
Status        : RollingForward
TargetOffer   : WindowsServer
TargetVersion : 20348.5773.261025
```

It does not change the OS build. If you no longer need it, review its progress and instance health, then cancel it with `Stop-AzVmssRollingUpgrade -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName`. Cancelling stops further batches; it does not reverse work already done.

## Mitigation

Change the image offer on the scale set to `windowsserver2022`. The scale set is kept. **The change replaces the OS disk of every instance.**

> [!WARNING]
> **.NET 6 is not installed on images from the `windowsserver2022` offer.** The old `WindowsServer` images shipped with .NET 6 preinstalled. After this change every instance is rebuilt without it. An application that depends on a machine-wide .NET 6 runtime fails to start on the new instances. On a Service Fabric cluster, unhealthy services can then stop the update from moving to the next node. Resolve this before you change the offer. See [.NET 6 is not installed on the new offer](#net-6-is-not-installed-on-the-new-offer).

### .NET 6 is not installed on the new offer

.NET 6 reached end of support on November 12, 2024, which is why the replacement images do not include it. The new image has no machine-wide .NET installation at all: `C:\Program Files\dotnet` does not exist, and later versions such as .NET 8 and .NET 10 are not included either. Every .NET runtime your application needs must come with the application or be installed separately.

Check whether your applications depend on the preinstalled runtime. Run this on an instance that is still on the old `WindowsServer` image (on the new image the command does not exist), then compare with the `runtimeconfig.json` of each application or check whether the application package carries its own runtime:

```powershell
dotnet --list-runtimes
```

Choose one of these before changing the offer, in order of preference:

1. **Move the application to a .NET version that is currently supported** and deploy it self-contained, so it does not depend on what is installed on the instance. Check the [.NET support policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core) when choosing the target; .NET 8 reached end of support on November 10, 2026. See [.NET application publishing overview](https://learn.microsoft.com/dotnet/core/deploying/).
1. **Temporary bridge: deploy the existing application self-contained**, bundling the runtime it needs in the application package. See [Publish as self-contained](https://learn.microsoft.com/dotnet/core/deploying/?pivots=visualstudio#publish-as-self-contained). Bundling .NET 6 removes the dependency on the image but does not restore support or security updates for the runtime.
1. **Temporary bridge: install the runtime with a Custom Script Extension.** On a Service Fabric node type it must run before the Service Fabric extension. Follow [Installing dependencies on virtual machine scaleset](../Deployment/Installing%20dependencies%20on%20virtual%20machine%20scaleset.md), which covers adding the extension and sequencing it with `provisionAfterExtensions`. The repository has example scripts:
   - [install-dotnet-60.ps1](../Scripts/install-dotnet-60.ps1) defaults to the x64 .NET runtime `6.0.6`. Pass `-dotnetDownloadUrl` and `-version` for the release you need from [Download .NET 6.0](https://dotnet.microsoft.com/download/dotnet/6.0). .NET 6 no longer receives security updates.
   - [install-dotnet-80.ps1](../Scripts/install-dotnet-80.ps1) defaults to the x64 .NET SDK `8.0.403`.

   Treat these scripts as starting points, not as proof that the runtime is present. They skip installation when the version reported by `dotnet --info` is equal or higher, which can be an SDK or a different major version than the one your application needs, and they do not fail the extension when the installer fails. Verify the runtime family, major version and architecture explicitly, and test application startup on a fresh instance of the new image.

The extension must be part of the scale set model before the offer change, because each instance runs its extensions again when its OS disk is replaced. Test the full sequence in a non-production environment.

### Before you start

1. Check the scale set upgrade policy mode.

   ```powershell
   (Get-AzVmss -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName).UpgradePolicy.Mode
   ```

   - `Automatic`: saving the change starts the update; there is no separate step. On a Service Fabric node type with Silver or Gold durability, Service Fabric still coordinates the update one upgrade domain at a time. On any other scale set, this mode gives no ordering guarantee and can update all instances at the same time.
   - `Rolling`: the change is applied in batches under the rolling upgrade policy.
   - `Manual`: the change only updates the model. Apply it to the instances afterwards, a few at a time, with `Update-AzVmssInstance -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName -InstanceId '<instance id>'`.
1. Back up anything you need and make sure nothing is stored only on the OS disk or the temporary disk. Attached data disks are kept, but that is not a backup. Extensions and custom scripts run again.
1. Confirm no application depends on a preinstalled .NET 6 runtime, or that the runtime is installed by an extension. See [.NET 6 is not installed on the new offer](#net-6-is-not-installed-on-the-new-offer).
1. Run the change in a non-production environment first.
1. Update your ARM template, Bicep or Terraform with the new offer, or the next deployment sets it back.

Additional checks for a Service Fabric classic cluster:

1. This procedure covers node types with Silver or Gold durability. Confirm the same durability value on the cluster node type and on the Service Fabric extension of the scale set, and that the extension `typeHandlerVersion` is `1.1` or later. See [How to Configure Service Fabric Cluster Automatic OS Image Upgrade](../Deployment/How%20to%20Configure%20Service%20Fabric%20Cluster%20Automatic%20OS%20Image%20Upgrade.md). Bronze node types need a separately validated procedure, even when the workload is stateless; open a support request.
1. Confirm all nodes are up, the cluster and applications are healthy, and no repair tasks are pending.

### Change the offer on a scale set or a Service Fabric classic node type

Set all four image properties in one call and keep your exact SKU, for example `2022-datacenter-core-g2`.

```powershell
Update-AzVmss -ResourceGroupName $resourceGroupName `
    -VMScaleSetName $scaleSetName `
    -ImageReferencePublisher 'MicrosoftWindowsServer' `
    -ImageReferenceOffer 'windowsserver2022' `
    -ImageReferenceSku '<your-current-sku>' `
    -ImageReferenceVersion 'latest'
```

When the command returns depends on the upgrade policy mode:

- `Automatic`: the command waits until every instance has been updated, which can take hours (142 minutes for a five-node Service Fabric node type in testing).
- `Manual`: the command returns `Succeeded` in seconds after updating only the model. Every instance stays on the old image with `LatestModelApplied` `False` until you run `Update-AzVmssInstance` for it. A `Succeeded` result does not mean the instances were upgraded; check them with the validation step below.
- `Rolling`: the change is applied in batches; when the command returns was not verified.

Closing the session does not stop an update in progress. To get the prompt back, add `-AsJob`; with `az vmss update`, add `--no-wait`.

There is no automatic rollback. Setting the offer back replaces the OS disks again and returns the instances to a build without the newer security fixes.

### Service Fabric classic clusters

On a node type that meets the prerequisites above, Service Fabric coordinates the update one upgrade domain at a time and approves each node before it restarts. Nodes that share an upgrade domain are replaced together. How long it takes depends on workload health, replica movement and repair task progress; plan for several hours. As a reference, two Silver node types with five upgrade domains, one with five nodes and one with seven, each took about two and a half hours, or roughly 30 minutes per upgrade domain.

If a node stays in `Disabling`, Service Fabric is waiting for a safety check, usually a replica that cannot move or a pending repair task. Nothing is forced. See [Troubleshoot service fabric repair jobs using sfx](./Troubleshoot%20service%20fabric%20repair%20jobs%20using%20sfx.md).

Do not turn on uncoordinated in-VM Windows Update as a substitute. Use OS image upgrades or a Service Fabric coordinated patching method described in [Patch the Windows operating system in your Service Fabric cluster](https://learn.microsoft.com/azure/service-fabric/how-to-patch-cluster-nodes-windows).

### Change the offer on a Service Fabric managed cluster

`Update-AzVmss` does not apply. Do not change the backing scale set of a managed cluster; manual changes to its resources are not supported. The image is set on the node type resource (`VMImageOffer`). The .NET 6 warning applies to managed clusters as well.

> [!IMPORTANT]
> The managed cluster documentation describes changing the OS SKU (`vmImageSku`) of an existing node type in place, not the offer. An in-place offer change from `WindowsServer` to `windowsserver2022` was tested on a three-node primary node type with the `Set-AzServiceFabricManagedNodeType -InputObject` commands below: the provider replaced one node at a time, all three nodes reached `20348.5873.261112` in 44 minutes, and the cluster stayed `Ready`. Run the change on a non-production cluster first. If the request is rejected, add a new node type on the `windowsserver2022` offer and move workloads to it, or open a support request.

Before you change the offer, confirm that the node type's `VMImageSku` and `VMImageVersion` exist on the new offer. A pinned `VMImageVersion` is kept as it is; set it to `latest` if you want automatic OS image upgrades, which also require `enableAutoOSUpgrade` on the cluster.

`Set-AzServiceFabricManagedNodeType` has no named parameter for the image, so pass the modified node type object. Repeat for each node type.

```powershell
$clusterName = '<cluster name>'
$nodeTypeName = '<node type name>'
Import-Module -Name Az.ServiceFabric

$nodeType = Get-AzServiceFabricManagedNodeType -ResourceGroupName $resourceGroupName -ClusterName $clusterName -Name $nodeTypeName
$nodeType.VMImageOffer = 'windowsserver2022'
Set-AzServiceFabricManagedNodeType -InputObject $nodeType -Verbose
```

The cmdlet waits until every node has been replaced (about 15 minutes per node in testing). If your session's access token expires while it waits, the cmdlet can report `Long Running Operation Failed` even though the update carries on; check the node type's `ProvisioningState` instead of retrying.

Check progress on the node type. When a node type image change is accepted, the provider reimages it one upgrade domain at a time; `ProvisioningState` shows `Updating` during the change and `Succeeded` when it is complete.

```powershell
Get-AzServiceFabricManagedNodeType -ResourceGroupName $resourceGroupName -ClusterName $clusterName -Name $nodeTypeName |
    Format-List Name, ProvisioningState, VMImageOffer, VMImageSku, VMImageVersion
```

If you deploy the cluster from an ARM template or Bicep, set `vmImageOffer` to `windowsserver2022` on each `Microsoft.ServiceFabric/managedClusters/nodeTypes` resource as well, or the next deployment sets it back. The portal also shows the image under **Node types** > the node type > **OS Image**; changing the offer from the portal was not verified.

See [Service Fabric managed cluster node types](https://learn.microsoft.com/azure/service-fabric/how-to-managed-cluster-modify-node-type#modify-the-os-sku-for-a-node-type) and [How to Configure Service Fabric Managed Cluster Automatic OS Image Upgrade](../Deployment/How%20to%20Configure%20Service%20Fabric%20Managed%20Cluster%20Automatic%20OS%20Image%20Upgrade.md).

## Validation

```powershell
Get-AzVmssVM -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName |
    Format-Table InstanceId, @{n = 'Offer'; e = { $_.StorageProfile.ImageReference.Offer } }, @{n = 'Version'; e = { $_.StorageProfile.ImageReference.ExactVersion } }, LatestModelApplied, ProvisioningState
```

```text
InstanceId Offer             Version           LatestModelApplied ProvisioningState
---------- -----             -------           ------------------ -----------------
0          windowsserver2022 20348.5873.261112               True Succeeded
1          windowsserver2022 20348.5873.261112               True Succeeded
```

`Updating` means the replacement has not finished. For Service Fabric, confirm in Service Fabric Explorer that every node is up and the cluster is healthy.

For a Service Fabric managed cluster, use the node type check in [Change the offer on a Service Fabric managed cluster](#change-the-offer-on-a-service-fabric-managed-cluster) instead: the change is complete when `ProvisioningState` is `Succeeded` and `VMImageOffer` is `windowsserver2022`, and Service Fabric Explorer shows every node up and the cluster healthy.

To follow the change while it runs:

- Use the `Version` column, not `ProvisioningState`. On a Service Fabric classic node type in `Automatic` mode, every instance has been seen to report `Updating` for the whole update, although only one upgrade domain is replaced at a time.
- The OS upgrade history (`Get-AzVmss -OSUpgradeHistory`) does not record it. The offer change is applied as a scale set model update, not as a rolling OS upgrade, so an empty history does not mean the change failed.
- With Azure CLI, `az vmss get-instance-view --instance-id <instance id>` reports the build the guest is running as `osVersion`.

Changing the offer does not turn automatic OS image upgrade on or off. If it was enabled with version `latest`, confirm it is still enabled and it continues on the new offer. If it was disabled or the version is pinned, keep using your patching process or enable it separately.

## Security updates missing on the old offer

For Windows Server 2022 the November 2026 update (KB5131090, build `20348.5870`) addressed several hundred vulnerabilities, 30 rated Critical, including CVE-2026-119958 (Windows LDAP), CVE-2026-116928 (Windows Search), CVE-2026-118146 and CVE-2026-118148 (Active Directory Domain Services) and CVE-2026-111497 (Brotli). These figures are from the Microsoft Security Update Guide as of December 1, 2026 and can change. See [KB5131090](https://support.microsoft.com/help/5131090) and the [November 2026 security updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Nov) for the current list, and confirm the installed OS build on an instance before concluding that a specific fix is missing.

## References

- [Deprecated Azure Marketplace images FAQ](https://learn.microsoft.com/azure/virtual-machines/deprecated-images)
- [Modify a Virtual Machine Scale Set](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-scale-set)
- [Automatic OS image upgrades](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade)

## Keywords

Windows Server 2022 scale set not patching, VMSS automatic OS image upgrade not upgrading, Service Fabric node type OS image, missing November 2026 security update, KB5131090, KB5136487, 20348.5773, 20348.5870, 20348.5873, windowsserver2022, WindowsServer offer, .NET 6 image deprecation, rolling upgrade targets old version, az vm image list partial name match, OS upgrade history empty after offer change, Azure Advisor Upgrade your VMSS to alternative image SKU, ScheduledForDeprecation, Service Health tracking ID 8PJS-_48 TrackingIdNotFound.
