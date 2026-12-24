# Automatic OS Image Upgrade may leave customer-installed software unpatched

Use this TSG for Windows Azure virtual machine scale sets (VMSS), including those that back Service Fabric clusters. Use it when a security update for software installed after OS provisioning is missing, or when you need to verify that the update persists through OS image upgrades and instance replacement. The workflow applies to runtimes, agents, and other application prerequisites. The update source and verification method depend on the software.

**Automatic OS Image Upgrade manages the OS image lifecycle. It is not a complete patch management solution for software installed after OS provisioning.** A missing update in this scenario is a potential gap in servicing coverage, not by itself evidence of an Azure platform defect.

If the retired Windows Server 2022 Marketplace offer no longer receives new images, see [Windows Server 2022 scale sets stop receiving OS image upgrades](./Windows%20Server%202022%20scale%20sets%20stop%20receiving%20OS%20image%20upgrades.md).

## Symptoms

- A patch assessment reports an applicable software security update as missing on an instance that runs a recent OS image.
- The VMSS image upgrade and extension provisioning report success, and the workload is healthy, but the software still lacks a fix.
- An instance that was patched in the guest no longer has the update after an OS image upgrade or reimage. New or replacement instances may also start with an older patch baseline.

## How the gap can occur

**Documented behavior:** [Automatic OS Image Upgrade](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade) replaces each upgraded instance's OS disk with one created from an eligible published image. It does not run Windows Update in place on the old disk. Azure applies the extensions and configuration specified in the VMSS model to the upgraded instance, including a configured Custom Script Extension (CSE). For Windows, the VMSS requirements call for `virtualMachineProfile.osProfile.windowsConfiguration.enableAutomaticUpdates` to be `false`. This turns off automatic in-guest Windows updates. It does not, by itself, disable the Windows Update Agent or prevent [explicit update installation](https://learn.microsoft.com/en-us/windows/deployment/update/waas-wu-settings#configure-automatic-updates). Other guest policies can affect what is available.

**Possible result:** When a CSE or an application deployment installs software that the image does not contain, that software gets only the updates that the image, installer, or a separate servicing process supplies. A base installer does not guarantee coverage for later security fixes. Patches installed only on the old OS disk do not carry over. A static provisioning payload can reintroduce an older software baseline after an upgrade or reimage, and on scale-out or instance replacement. A gap can also exist on initial deployment, before any image upgrade runs.

The VMSS automatic image upgrade article describes when an extra Windows Update process is not required for OS image servicing. It does not explicitly address the security update state of separately installed software. Microsoft documents [application deployment and updates on scale sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-deploy-app#install-applications-with-os-updates) separately.

### Example: Windows Server 2016 and .NET Framework 4.8

This example starts from a Windows Server 2016 Marketplace image with .NET Framework 4.7.2. Do not assume that every Windows Server 2016 image has the same runtime. The [Windows and .NET Framework version table](https://learn.microsoft.com/en-us/dotnet/framework/install/versions-and-dependencies) describes Windows defaults and installable versions, not the contents of each Marketplace image revision. Verify the publisher, offer, SKU, and exact version for the original and replacement images.

1. A Windows VMSS has Automatic OS Image Upgrade enabled and automatic in-guest Windows updates disabled. Its selected image does not include .NET Framework 4.8.
2. A CSE installs .NET Framework 4.8 from a base redistributable. Microsoft later releases a security update that applies to that runtime on Windows Server 2016.
3. Azure publishes a newer eligible image. The VMSS successfully replaces the OS disk, and the CSE reinstalls .NET Framework 4.8 from the same package if the new image still lacks it. Automatic in-guest updates remain disabled.
4. If neither the new image nor the provisioning or guest servicing process supplies the applicable fix, the runtime may remain vulnerable even though the image upgrade completed successfully.

```text
Updated Marketplace OS image
            |
            v
Automatic OS Image Upgrade replaces the OS disk
            |
            v
CSE installs .NET Framework 4.8 if the image lacks it
            |
            v
Automatic in-guest Windows updates remain off
            |
            v
Does the image, provisioning, or a supported guest patch process
supply the applicable .NET Framework security fixes?
            |
       +----+----+
      Yes        No
       |         |
       v         v
  Fixes present  Potentially vulnerable runtime
```

### Common scenarios

| Configuration | What to verify |
| --- | --- |
| The platform image contains the required software and applicable fixes. | The replacement image delivers those fixes. Verify the actual image version on the instance and any changes made after deployment. |
| The image lacks the software and an extension runs a base installer. | Verify which, if any, applicable security updates are installed afterward. |
| An administrator patches the running instance. | Confirm that the next OS disk also receives the update or a superseding fix. A one-time install is not persistent across OS disk replacement. |
| Provisioning installs the software and applicable security updates. | Verify that the payload is current, completes any required reboot, and reports patch failures. |
| An Azure Compute Gallery image contains the software and applicable fixes. | Patch coverage depends on the image build, publication, replication, and rollout of the verified version. |

## Confirm that this TSG applies

### 1. Verify the model and instance state

For each affected scale set, record the orchestration mode, configured image publisher, offer, SKU, version, and region. For gallery images, record the image definition and exact image version instead. Inspect `upgradePolicy.automaticOSUpgradePolicy.enableAutomaticOSUpgrade` and `virtualMachineProfile.osProfile.windowsConfiguration.enableAutomaticUpdates` in the VMSS model. Check [OS upgrade history](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#get-the-history-of-automatic-os-image-upgrades) for the target version, timing, and result. For scale sets managed by another service, use its supported management interface. See [Service Fabric considerations](#service-fabric-considerations) for managed clusters.

Record the actual image version on each instance: for a Marketplace image, check `properties.storageProfile.imageReference.exactVersion` in the [VMSS VM model for Uniform orchestration](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machine-scale-set-vms/get) or the [VM model for Flexible orchestration](https://learn.microsoft.com/en-us/rest/api/compute/virtual-machines/get), as applicable and accessible. A configured value of `latest`, the latest available Marketplace version, or a guest OS build does not establish which image revision an instance received. If the exact version is unavailable, mark it as unknown.

Record what installs the software, the payload version and prerequisites, and the instance provisioning result. Compare extension or application deployment timestamps with the OS upgrade and patch installation timestamps. For a CSE, check the [extension log and installer output](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#troubleshoot-and-support), not only the provisioning status. Where extensions have dependencies, use [VMSS extension sequencing](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-extension-sequencing) to check `provisionAfterExtensions`. Check the effective guest update policy and the software's configured update source. Do not share protected settings, credentials, or signed download URLs in diagnostic output.

### 2. Establish a pristine image baseline

Deploy an isolated test VM from the exact Marketplace or gallery image version used by the affected instance. Do not use `latest` or apply workload extensions or prerequisites. Before guest updates change the baseline, record the Windows build, architecture, software versions, and applicable update evidence. If the image changed during the upgrade, check both the previous and replacement image versions where available. If you cannot obtain the exact image revision, do not use a different revision to conclude what the original image contained.

### 3. Identify the installed software and applicable fixes

Identify the product, version, architecture, and installation scope on the baseline VM and on each affected instance. Use the vendor's security advisory to identify the fix for the version the workload actually uses. For software that bundles its dependencies, inspect the bundled copy as well as any system-wide installation.

**.NET Framework example:** Run the following on the baseline VM and affected instance. Use 64-bit Windows PowerShell on a 64-bit OS.

```powershell
Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full' |
    Select-Object Release, Version
```

Use [Microsoft's release key table](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed#net-framework-45-and-later-versions) to interpret `Release`. It identifies the installed .NET Framework product release, not its complete security patch level. .NET Framework 4.x releases are in-place updates to the 4.x line, not side-by-side 4.x installs. A missing `Full` key in the correct registry view indicates that this test did not find .NET Framework 4.5 or later.

**Modern .NET is different.** For .NET Core and .NET 5 or later, use the [modern .NET runtime inventory](https://learn.microsoft.com/en-us/dotnet/core/install/how-to-detect-installed-versions) and check how the app receives runtime updates. The .NET Framework registry key does not identify modern .NET or copies bundled with an application.

### 4. Inspect installed update evidence

Check the product's installed version and update inventory against the vendor's advisory. The Windows servicing inventory does not cover every installer or application updater. For .NET Framework, use [Get-WindowsPackage](https://learn.microsoft.com/en-us/powershell/module/dism/get-windowspackage) to list Windows servicing packages. Run this initial filter in an elevated Windows PowerShell session:

```powershell
Get-WindowsPackage -Online |
    Where-Object -Property PackageName -Match 'DotNet|NetFx' |
    Select-Object PackageName, PackageState, InstallTime
```

This is only a name filter. An empty result does not prove an update is missing. Review the full Component-Based Servicing (CBS) package inventory:

```powershell
Get-WindowsPackage -Online
```

Review the installed state, Windows Update history, and CBS logs if an install was attempted. Use the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide) to identify the applicable fix and the KB article or [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/) to check OS, architecture, framework version, prerequisites, and supersedence. Check the KB's file information or linked update manifest. The absence of a particular KB number is not proof of a missing fix when an installed update supersedes it. Do not treat an install-pending package as an active fix. Check again after any required reboot.

For the Windows Server 2016 example, the [December 2026 .NET Framework release notes](https://learn.microsoft.com/en-us/dotnet/framework/release-notes/2026/12-08-december-cumulative-update#summary-tables) list `KB5134786` for the group that includes 4.7.2 and [KB5137295](https://support.microsoft.com/help/5137295) for 4.8. The 4.8 update requires 4.8 to be installed. Do not count the 4.7.2 update as coverage for 4.8. After the CSE installs 4.8, check for the applicable fix or a superseding update. If the fix is missing at that point, the node has a servicing gap even if no OS image upgrade has run yet.

### 5. Verify relevant binary versions

When the vendor lists fixed files, compare the files the workload uses with that list. For the .NET Framework example, if the update manifest lists `clr.dll`, read the file version for the applicable architectures. Run these commands separately on each VM:

```powershell
(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework\v4.0.30319\clr.dll").VersionInfo |
    Select-Object FileName, FileVersion
```

```powershell
(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework64\v4.0.30319\clr.dll").VersionInfo |
    Select-Object FileName, FileVersion
```

If the manifest lists `System.Web.dll` or another file instead, use the corresponding file name and installed path. A missing path is not patch evidence. Compare file versions with the applicable KB or official file manifest for the same Windows version, .NET Framework release, and architecture. Do not use one DLL or file version as a universal patch threshold.

### 6. Compare the pristine image and deployed instance

For each instance, record what was already in the image, what provisioning added, which fixes apply, and which are installed, superseded, pending, or missing. Use both package and file evidence when available. If the image already includes the runtime and fixes, or provisioning supplied them, this gap does not explain the finding. If a fix applies and is missing, determine which process was expected to deliver it before you attribute the gap. If applicability or evidence is incomplete, record the result as **unknown**, not vulnerable or compliant.

### 7. Test lifecycle persistence

Use a non-production scale set that matches the orchestration mode, image policy, and provisioning configuration. For a service-managed scale set, use a test deployment of that service and its supported operations. Check after initial deployment, automatic OS image upgrade, reimage, scale-out, and instance replacement. Record the exact image version and patch state before and after each operation where a before state exists. Wait for provisioning and any required reboot, then verify the fixes and workload health. If a fix was missing at initial deployment, do not attribute its absence to an upgrade. If a previously verified fix is missing after a completed upgrade, the upgrade reintroduced the gap for that instance.

## Mitigation

1. **Maintain a patched custom image.** Where supported, use an [Azure Compute Gallery image for VMSS](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#automatic-os-image-upgrade-for-custom-images). Include the required software and applicable Windows and software security updates in the image build. Complete required reboots and verify the fixes before publication. Publish an eligible version, replicate it to the target regions, and make it eligible for `latest`. Verify the rollout and patch state on the instances.
2. **Maintain post-provisioning installation.** Detect the installed version and patch state. Install the software only when necessary and apply the applicable updates without overwriting a newer patched version. Coordinate required reboots with the workload's availability controls. Do not restart from inside the [Custom Script Extension](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows#tips). Verify that the fixes took effect, report failures, and retest the instance lifecycle when the payload changes.
3. **Use independent guest patch management only where supported.** Verify the patch or assessment operation against the orchestration mode, update source, and workload's reboot requirements. The [VMSS requirements](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-automatic-upgrade#requirements-for-configuring-automatic-os-image-upgrade) exclude `AutomaticByPlatform` from the scale set model when Automatic OS Image Upgrade is enabled. Do not assume that Azure Update Manager is compatible with every configuration. Do not turn automatic Windows updates back on as a workaround. If no supported guest path is available, use the image or provisioning option.
4. **Assess patch compliance continuously.** Check the software and applicable updates on deployed instances, including newly created and replaced instances. Reassess when a fix ships or the image or payload changes. Track unknown or pending results separately from missing and verified fixes. Use OS image upgrade status and workload health to assess rollout progress, not to close a patch finding.

## Service Fabric considerations

- **Classic (unmanaged) clusters:** Map each affected node type to its VMSS. Use the [classic cluster configuration TSG](../Deployment/How%20to%20Configure%20Service%20Fabric%20Cluster%20Automatic%20OS%20Image%20Upgrade.md) to check durability, eligibility, and upgrade settings.
- **Managed clusters:** Use the [managed cluster configuration TSG](../Deployment/How%20to%20Configure%20Service%20Fabric%20Managed%20Cluster%20Automatic%20OS%20Image%20Upgrade.md) to check `enableAutoOSUpgrade`, the node type image, [node type extensions](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-managed-cluster-vmss-extension), and upgrade or repair status. Use the [managed cluster custom image procedure](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-deploy-custom-image) for gallery image configuration. Do not change the backing VMSS, add extensions to it directly, or reimage its instances through Compute APIs as a workaround.
- **Both cluster types:** Check the [Service Fabric OS support matrix](https://learn.microsoft.com/en-us/azure/service-fabric/service-fabric-versions#supported-windows-versions-and-support-end-date) and [Windows patching guidance](https://learn.microsoft.com/en-us/azure/service-fabric/how-to-patch-cluster-nodes-windows). Do not substitute in-place Windows OS patching for image upgrades or assume that Patch Orchestration Application can run alongside Automatic OS Image Upgrade. Plan changes and reboots by upgrade domain. Preserve capacity and quorum, and stop if cluster, application, replica, or patch checks fail. Service Fabric health does not establish patch compliance.

## Important distinctions

```text
Latest OS image                     != Latest customer-installed software
Successful OS image upgrade         != Complete software security compliance
Installed .NET Framework release    != Installed .NET Framework security patch level
Healthy instance                     != Fully patched instance
Automatic Windows updates disabled  != All explicit patch installation blocked
```
