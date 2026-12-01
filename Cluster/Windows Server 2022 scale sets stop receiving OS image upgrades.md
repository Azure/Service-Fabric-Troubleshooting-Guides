# Windows Server 2022 scale sets stop receiving OS image upgrades

Use this TSG for any Azure virtual machine scale set that runs a Windows Server 2022 Azure Marketplace image from the `WindowsServer` offer and no longer receives new OS builds. This includes Service Fabric cluster node types (classic and managed), but the cause is not specific to Service Fabric. Scale sets with automatic OS image upgrade enabled see it first; every scale set on that offer is affected. See [Scale sets without automatic OS image upgrade](#scale-sets-without-automatic-os-image-upgrade).

## Symptoms

- Instances remain on OS build `20348.5773` although `20348.5870` (November 10, 2026) and later builds have been released.
- A vulnerability scanner reports the November 2026 or a later Windows security update as missing.
- A manual OS rolling upgrade runs for a long time without output, and its target is the version already installed.
- The scale set and the activity log show no error. For Service Fabric, the cluster shows no error either.

## Cause

The Windows Server 2022 Marketplace images that include .NET 6 (image offer `WindowsServer`) were retired and replaced by a new offer, `windowsserver2022`, with the same SKU names. See [Incoming Changes for Window Server 2022 Marketplace Image Users](https://techcommunity.microsoft.com/blog/azurecompute/incoming-changes-for-window-server-2022-marketplace-image-users/4262423). The retired images receive no new versions once deprecation begins; the newest Windows Server 2022 version on the old offer is `20348.5773.261025`.

[Automatic OS image upgrade](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade) only moves a scale set to newer versions within its configured publisher, offer and SKU. It finds nothing newer on the old offer and reports the scale set as up to date. Nothing fails.

| Date | What happens |
| --- | --- |
| June 9, 2026 | Announced start of deprecation for the old images |
| October 2026 | Newest Windows Server 2022 version on the old offer |
| November 10, 2026 | First security build available only on the new offer |
| Early 2027 | New deployments, scale-out and reimage using the old images are blocked |
| March 31, 2027 | [Service Fabric support for Windows Server 2022](https://learn.microsoft.com/azure/service-fabric/service-fabric-versions) ends |

The update is not delayed on the old offer. Other Windows Server versions on that offer received their November 2026 builds.

Not affected: Windows Server 2016, 2019 and 2025 SKUs on the `WindowsServer` offer, and scale sets already on `windowsserver2022`. Standalone virtual machines keep receiving updates through Windows Update, but they cannot be reimaged or redeployed from the old images after enforcement.

### Scale sets without automatic OS image upgrade

The retired offer affects a scale set whether or not automatic OS image upgrade is enabled. Only the way you notice differs.

| Configuration | What happens on the old offer |
| --- | --- |
| Automatic OS image upgrade enabled | No new upgrade is scheduled after the October 2026 build. |
| `version: latest`, automatic OS image upgrade disabled | Nothing changes on its own. A manual OS upgrade, a reimage, or a scale-out resolves `latest` to `20348.5773.261025`, so new and reimaged instances come up on the October 2026 build. |
| Pinned image version | You cannot pin a newer version, because none exists on the old offer. |
| All of the above | In early 2027, scale-out, reimage and new deployments that use the old images are blocked. |

Instances that are patched in-guest by Windows Update keep receiving updates while they run, but every reimaged or newly added instance starts from the October 2026 build. Service Fabric nodes are not patched in-guest.

Creating or scaling a scale set on the old offer already returns this warning: `This image MicrosoftWindowsServer:WindowsServer:2022-datacenter:latest is scheduled for deprecation and will be blocked after February 01, 2027.`

The mitigation is the same in every case: change the offer to `windowsserver2022`.

### Notification

Subscriptions using the retired images were notified through Azure Service Health.

| | |
| --- | --- |
| Tracking ID | **8PJS-_48** |
| Title | Deprecation notice: Migrate to new Microsoft Marketplace Windows Server 2022 images by 9 June 2026 |
| Published | March 19, 2026; last updated May 28, 2026 |
| Where to find it | Azure portal > **Service Health** > **Health advisories** |
| Also sent as | Email to subscription Owner and Account Admin roles, and an Azure Advisor recommendation |

If nobody on your team saw it, check who holds those roles on the subscription. To notify more people of future advisories, create a Service Health alert with an action group.

## Confirm that this TSG applies

Check the image reference of the scale set. For a Service Fabric classic cluster, the scale set is the node type.

```powershell
(Get-AzVmss -ResourceGroupName $resourceGroupName -VMScaleSetName $scaleSetName).VirtualMachineProfile.StorageProfile.ImageReference
```

```azurecli
az vmss show --resource-group <resource-group> --name <scale-set-name> --query "virtualMachineProfile.storageProfile.imageReference"
```

```json
{
  "offer": "WindowsServer",
  "publisher": "MicrosoftWindowsServer",
  "sku": "2022-datacenter",
  "version": "latest"
}
```

This TSG applies if `offer` is `WindowsServer` and `sku` starts with `2022-`.

In the Azure portal, open the scale set, select **JSON View** on the **Overview** page, and find `virtualMachineProfile.storageProfile.imageReference`.

To find every affected scale set in your subscriptions, run this query in Azure Resource Graph Explorer:

```kusto
resources
| where type =~ 'microsoft.compute/virtualmachinescalesets'
| extend img = properties.virtualMachineProfile.storageProfile.imageReference
| where img.publisher =~ 'MicrosoftWindowsServer' and img.offer =~ 'WindowsServer' and img.sku startswith '2022-'
| project subscriptionId, resourceGroup, name, location, sku = tostring(img.sku)
```

### Service Fabric managed clusters

For a managed cluster, check the node type resource, not the backing scale set. A node type with `vmImageOffer` `WindowsServer` and a `2022-*` `vmImageSku` uses the retired images, and automatic OS image upgrade (`enableAutoOSUpgrade`) has no newer version to apply.

```azurecli
az rest --method get --url "https://management.azure.com/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ServiceFabric/managedClusters/<cluster-name>/nodeTypes?api-version=2024-04-01" --query "value[].{nodeType:name, offer:properties.vmImageOffer, sku:properties.vmImageSku, version:properties.vmImageVersion}"
```

```json
[
  {
    "nodeType": "nt1",
    "offer": "WindowsServer",
    "sku": "2022-Datacenter",
    "version": "latest"
  }
]
```

### List available image versions by offer

Replace the region and SKU with yours. The filter is needed because the offer and SKU options of `az vm image list` match by prefix.

```azurecli
az vm image list -l <region> -p MicrosoftWindowsServer -f WindowsServer -s 2022-datacenter --all --query "[?offer=='WindowsServer' && sku=='2022-datacenter'].version" -o tsv
```

```text
20348.5622.260906
20348.5761.261013
20348.5773.261025
```

```azurecli
az vm image list -l <region> -p MicrosoftWindowsServer -f windowsserver2022 -s 2022-datacenter --all --query "[?offer=='windowsserver2022' && sku=='2022-datacenter'].version" -o tsv
```

```text
20348.5773.261025
20348.5870.261110
20348.5873.261112
```

### If you started a manual rolling upgrade

The OS upgrade history shows a target equal to the installed version and no error.

```azurecli
az vmss get-os-upgrade-history --resource-group <resource-group> --name <scale-set-name>
```

```json
{
  "runningStatus": { "code": "RollingForward" },
  "startedBy": "User",
  "targetImageReference": { "offer": "WindowsServer", "sku": "2022-datacenter", "version": "20348.5773.261025" }
}
```

It does not change the OS build. It is safe to cancel.

## Mitigation

Change the image offer on the scale set to `windowsserver2022`. The scale set is kept. **The change replaces the OS disk of every instance.**

> [!WARNING]
> **.NET 6 is not installed on images from the `windowsserver2022` offer.** The old `WindowsServer` images shipped with .NET 6 preinstalled. After this change every instance is rebuilt without it. An application that depends on a machine-wide .NET 6 runtime fails to start on the new instances. On a Service Fabric cluster, unhealthy services can then stop the update from moving to the next node. Resolve this before you change the offer. See [.NET 6 is not installed on the new offer](#net-6-is-not-installed-on-the-new-offer).

### .NET 6 is not installed on the new offer

.NET 6 reached end of support on November 12, 2024, which is why the replacement images do not include it. Future versions such as .NET 8 and .NET 10 are not included in the image either.

Check whether your applications depend on the preinstalled runtime. On a current instance, list the machine-wide runtimes, then compare with the `runtimeconfig.json` of each application or check whether the application package carries its own runtime:

```powershell
dotnet --list-runtimes
```

Choose one of these before changing the offer, in order of preference:

1. **Move the application to a supported .NET version** and deploy it self-contained, so it does not depend on what is installed on the instance. See [.NET application publishing overview](https://learn.microsoft.com/dotnet/core/deploying/) and the [.NET support policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core).
1. **Deploy the existing application self-contained**, bundling the runtime it needs in the application package. See [Publish as self-contained](https://learn.microsoft.com/dotnet/core/deploying/?pivots=visualstudio#publish-as-self-contained).
1. **Install the runtime with a Custom Script Extension.** On a Service Fabric node type it must run before the Service Fabric extension. Follow [Installing dependencies on virtual machine scaleset](../Deployment/Installing%20dependencies%20on%20virtual%20machine%20scaleset.md), which covers adding the extension and sequencing it with `provisionAfterExtensions`. Example scripts:
   - [install-dotnet-80.ps1](../Scripts/install-dotnet-80.ps1) for .NET 8.
   - [install-dotnet-60.ps1](../Scripts/install-dotnet-60.ps1) for .NET 6. The script defaults to runtime `6.0.6`; pass `-dotnetDownloadUrl` and `-version` for the release you need from [Download .NET 6.0](https://dotnet.microsoft.com/download/dotnet/6.0). .NET 6 no longer receives security updates, so use this only as a bridge while you migrate.

The extension must be part of the scale set model before the offer change, because each instance runs its extensions again when its OS disk is replaced. Test the full sequence in a non-production environment.

### Before you start

1. Check the scale set upgrade policy mode.

   ```azurecli
   az vmss show --resource-group <resource-group> --name <scale-set-name> --query upgradePolicy.mode
   ```

   - `Automatic`: saving the change starts the update; there is no separate step. Unless the scale set is a Service Fabric node type with Silver or Gold durability, this mode gives no ordering guarantee and can update all instances at the same time.
   - `Rolling`: the change is applied in batches under the rolling upgrade policy.
   - `Manual`: the change only updates the model. Apply it to the instances afterwards with `az vmss update-instances` or a rolling upgrade.
1. Make sure nothing you need is stored only on the OS disk. Data disks are kept. Extensions and custom scripts run again.
1. Confirm no application depends on a preinstalled .NET 6 runtime, or that the runtime is installed by an extension. See [.NET 6 is not installed on the new offer](#net-6-is-not-installed-on-the-new-offer).
1. Run the change in a non-production environment first.
1. Update your ARM template, Bicep or Terraform with the new offer, or the next deployment sets it back.

Additional checks for a Service Fabric classic cluster:

1. Confirm the node type's durability is Silver or Gold, with the same value on the cluster node type and on the Service Fabric extension of the scale set. See [How to Configure Service Fabric Cluster Automatic OS Image Upgrade](../Deployment/How%20to%20Configure%20Service%20Fabric%20Cluster%20Automatic%20OS%20Image%20Upgrade.md). Do not use this procedure on a Bronze node type that hosts stateful services; open a support request.
1. Confirm all nodes are up, the cluster and applications are healthy, and no repair tasks are pending.

### Change the offer

Set all four image properties in one call and keep your exact SKU, for example `2022-datacenter-core-g2`.

```powershell
Update-AzVmss -ResourceGroupName $resourceGroupName `
    -VMScaleSetName $scaleSetName `
    -ImageReferencePublisher 'MicrosoftWindowsServer' `
    -ImageReferenceOffer 'windowsserver2022' `
    -ImageReferenceSku '<your-current-sku>' `
    -ImageReferenceVersion 'latest'
```

```azurecli
az vmss update --resource-group <resource-group> --name <scale-set-name> --set virtualMachineProfile.storageProfile.imageReference.publisher=MicrosoftWindowsServer virtualMachineProfile.storageProfile.imageReference.offer=windowsserver2022 virtualMachineProfile.storageProfile.imageReference.sku=<your-current-sku> virtualMachineProfile.storageProfile.imageReference.version=latest
```

The command waits for the update and can stay open for a long time. Closing the terminal does not stop the update.

There is no automatic rollback. Setting the offer back replaces the OS disks again and returns the instances to a build without the newer security fixes.

### Service Fabric classic clusters

Service Fabric updates one upgrade domain at a time and approves each node before it restarts. Plan for several hours.

If a node stays in `Disabling`, Service Fabric is waiting for a safety check, usually a replica that cannot move or a pending repair task. Nothing is forced. See [Troubleshoot service fabric repair jobs using sfx](./Troubleshoot%20service%20fabric%20repair%20jobs%20using%20sfx.md).

Do not patch the nodes with in-VM Windows Update instead. See [Patch the Windows operating system in your Service Fabric cluster](https://learn.microsoft.com/azure/service-fabric/how-to-patch-cluster-nodes-windows).

### Service Fabric managed clusters

The scale set commands above do not apply. Do not change the backing scale set of a managed cluster; manual changes to its resources are not supported. Change `vmImageOffer` on the node type resource. The managed cluster provider then reimages the node type one upgrade domain at a time. The .NET 6 warning applies to managed clusters as well.

`az sf managed-node-type update` and the named parameters of `Set-AzServiceFabricManagedNodeType` do not include the image properties. Use one of the following for each node type.

PowerShell, passing the modified node type object:

```powershell
$resourceGroupName = '<resource group name>'
$clusterName = '<cluster name>'
$nodeTypeName = '<node type name>'
Import-Module -Name Az.ServiceFabric

$nodeType = Get-AzServiceFabricManagedNodeType -ResourceGroupName $resourceGroupName -ClusterName $clusterName -Name $nodeTypeName
$nodeType | Select-Object Name, VMImagePublisher, VMImageOffer, VMImageSku, VMImageVersion
$nodeType.VMImageOffer = 'windowsserver2022'
Set-AzServiceFabricManagedNodeType -InputObject $nodeType -Verbose
```

Azure CLI, updating the node type resource:

```azurecli
az resource update --ids "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ServiceFabric/managedClusters/<cluster-name>/nodeTypes/<node-type-name>" --api-version 2024-04-01 --set properties.vmImageOffer=windowsserver2022
```

ARM template or Bicep: set `vmImageOffer` to `windowsserver2022` on each `Microsoft.ServiceFabric/managedClusters/nodeTypes` resource and redeploy. Do this even if you used a command, or the next deployment sets the offer back.

```json
"vmImagePublisher": "MicrosoftWindowsServer",
"vmImageOffer": "windowsserver2022",
"vmImageSku": "2022-Datacenter",
"vmImageVersion": "latest"
```

Portal: open the managed cluster, select **Node types**, select the node type, and change **OS Image**.

Check progress on the node type. `provisioningState` shows `Updating` during the change and `Succeeded` when it is complete.

```azurecli
az resource show --ids "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ServiceFabric/managedClusters/<cluster-name>/nodeTypes/<node-type-name>" --api-version 2024-04-01 --query "{offer:properties.vmImageOffer, sku:properties.vmImageSku, version:properties.vmImageVersion, state:properties.provisioningState}"
```

See [Service Fabric managed cluster node types](https://learn.microsoft.com/azure/service-fabric/how-to-managed-cluster-modify-node-type#modify-the-os-sku-for-a-node-type) and [How to Configure Service Fabric Managed Cluster Automatic OS Image Upgrade](../Deployment/How%20to%20Configure%20Service%20Fabric%20Managed%20Cluster%20Automatic%20OS%20Image%20Upgrade.md).

## Validation

```azurecli
az vmss list-instances --resource-group <resource-group> --name <scale-set-name> --query "[].{instance:instanceId, offer:storageProfile.imageReference.offer, version:storageProfile.imageReference.exactVersion, state:provisioningState}" -o table
```

```text
Instance    Offer              Version            State
----------  -----------------  -----------------  ---------
0           windowsserver2022  20348.5873.261112  Succeeded
1           windowsserver2022  20348.5873.261112  Succeeded
```

`Updating` means the replacement has not finished. For Service Fabric, confirm in Service Fabric Explorer that every node is up and the cluster is healthy. Automatic OS image upgrades continue on the new offer.

## Security updates missing on the old offer

For Windows Server 2022 the November 2026 update (KB5131090, build `20348.5870`) addressed several hundred vulnerabilities, 30 rated Critical, including CVE-2026-119958 (Windows LDAP), CVE-2026-116928 (Windows Search), CVE-2026-118146 and CVE-2026-118148 (Active Directory Domain Services) and CVE-2026-111497 (Brotli). See the [Security Update Guide](https://msrc.microsoft.com/update-guide) for the current list.

## References

- [Deprecated Azure Marketplace images FAQ](https://learn.microsoft.com/azure/virtual-machines/deprecated-images)
- [Modify a Virtual Machine Scale Set](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-scale-set)
- [Automatic OS image upgrades](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade)

## Keywords

Windows Server 2022 scale set not patching, VMSS automatic OS image upgrade not upgrading, Service Fabric node type OS image, missing November 2026 security update, KB5131090, KB5136487, 20348.5773, 20348.5870, 20348.5873, windowsserver2022, WindowsServer offer, .NET 6 image deprecation, rolling upgrade targets old version.
