# Installing and Troubleshooting the GNS3 VM with VMware Workstation on Windows 11

## Purpose

This guide explains how to import the GNS3 VM into VMware Workstation, connect it to the GNS3 desktop application, and resolve the most common Windows 11 problems:

- GNS3 cannot find `vmrun.exe`
- the GNS3 VM starts but reports `KVM support available: False`
- VMware reports that virtualized Intel VT-x/EPT or AMD-V/RVI is unavailable
- the VM fails to start because Hyper-V or Virtualization-Based Security is using hardware virtualization

---

## Requirements

Before starting, make sure you have:

- Windows 11
- [GNS3 desktop installed](https://gns3.com/software/download)
- [VMware Workstation](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Workstation%20Pro&freeDownloads=true) installed (create account or log in)
- the [GNS3 VM](https://gns3.com/software/download-vm) package that matches your GNS3 version
- hardware virtualization enabled in BIOS/UEFI
- enough memory and CPU capacity for the GNS3 VM and its appliances

> Keep Intel VT-x/VT-d or AMD-V enabled in BIOS. Do **not** disable CPU virtualization in BIOS to fix a VMware conflict.

---

## 1. Import the GNS3 VM into VMware Workstation

1. Extract the downloaded GNS3 VM archive.
2. Open VMware Workstation.
3. Select **File → Open**.
4. Select the extracted GNS3 VM `.ova` or `.ovf` file.
5. Keep the virtual machine name as **GNS3 VM**.
6. Choose a storage location and complete the import.
7. Do not start the VM yet if you still need to review its processor settings.

Keep the GNS3 desktop version and GNS3 VM version aligned whenever possible.

---

## 2. Configure the VMware processor settings

With the GNS3 VM powered off:

1. Right-click **GNS3 VM** in VMware Workstation.
2. Select **Settings**.
3. Open **Processors**.
4. Configure a reasonable number of virtual CPUs for your computer. A small lab can usually begin with:
   - **Number of processors:** `1`
   - **Number of cores per processor:** `2` or `3`
5. Under **Virtualization engine**, enable:
   - **Virtualize Intel VT-x/EPT or AMD-V/RVI**
6. Leave these options disabled unless you specifically need them:
   - Virtualize CPU performance counters
   - Virtualize IOMMU

The first option is important because it exposes hardware virtualization to the Linux system inside the GNS3 VM. This allows the GNS3 VM to use KVM acceleration.

---

## 3. Start and verify the GNS3 VM in VMware

Start the GNS3 VM directly in VMware Workstation.

After booting, its console should display information similar to:

```text
GNS3 server version: 2.x
Virtualization: vmware
KVM support available: True
IP: 192.168.x.x
```

If the VM displays an IP address, the VM has booted and obtained network connectivity.

If it reports:

```text
KVM support available: False
```

continue to the nested-virtualization troubleshooting section below.

![GNS3 VM showing KVM support unavailable](gns3-vm-kvm-false.png)

---

## 4. Connect the GNS3 desktop application to the VM

1. Open GNS3.
2. Go to **Edit → Preferences → GNS3 VM**.
3. Enable **Enable the GNS3 VM**.
4. Select:

```text
VMware Workstation / Player
```

5. Click **Refresh**.
6. Select the imported **GNS3 VM** from the VM list.
7. Choose the desired vCPU and RAM allocation.
8. Click **Apply**, then **OK**.

When the integration is working, the GNS3 VM server status should appear green in the GNS3 interface.

---

# Troubleshooting

## Problem A: GNS3 cannot find `vmrun.exe`

### Error

```text
Error while saving settings:
GNS3VM: Error while executing VMware command:
Could not find VMware vmrun, please make sure it is installed.
```

![GNS3 vmrun error](gns3-vmrun-error.png)

![GNS3 vmrun error dialog](gns3-vmrun-error-dialog.png)

### What this means

GNS3 uses VMware's `vmrun.exe` command-line utility to start, stop, and control the GNS3 VM. VMware may be installed correctly while its installation directory is not available in the Windows `PATH` variable.

### Fix

#### 1. Find `vmrun.exe`

Check the usual VMware Workstation directory:

```text
C:\Program Files (x86)\VMware\VMware Workstation\
```

or:

```text
C:\Program Files\VMware\VMware Workstation\
```

Confirm that `vmrun.exe` exists there.

#### 2. Test it from Command Prompt

Open a new Command Prompt and run:

```cmd
where vmrun
```

Then test:

```cmd
vmrun
```

If Windows says the command is not recognized, add the folder containing `vmrun.exe` to `PATH`.

#### 3. Add VMware to the system PATH

1. Press `Win + R`.
2. Enter:

```text
sysdm.cpl
```

3. Open **Advanced → Environment Variables**.
4. Under **System variables**, select **Path** and click **Edit**.
5. Click **New**.
6. Add the folder containing `vmrun.exe`, for example:

```text
C:\Program Files (x86)\VMware\VMware Workstation\
```

7. Save all dialogs.
8. Close and reopen GNS3.

You may also need to sign out of Windows or restart the computer before all applications see the updated PATH.

#### 4. Verify again

Open a new Command Prompt:

```cmd
where vmrun
```

A correct result should display the full path to `vmrun.exe`.

Then return to:

```text
GNS3 → Edit → Preferences → GNS3 VM
```

Click **Refresh** and select the GNS3 VM.

---

## Problem B: `KVM support available: False`

### Meaning

The GNS3 VM is running, but VMware is not passing hardware virtualization through to the guest. QEMU devices may run very slowly or fail to start.

### Check 1: BIOS/UEFI virtualization

Open **Task Manager → Performance → CPU** and confirm:

```text
Virtualization: Enabled
```

If it is disabled, enable the appropriate option in BIOS/UEFI:

- Intel Virtualization Technology / VT-x
- Intel VT-d, when available
- AMD SVM / AMD-V

Do not disable these options.

### Check 2: VMware nested virtualization

Power off the GNS3 VM and verify that this setting is enabled:

```text
Virtualize Intel VT-x/EPT or AMD-V/RVI
```

Then start the VM again.

### Check 3: Windows hypervisor state

Open **Command Prompt as Administrator** and run:

```cmd
systeminfo
```

If the bottom of the output contains:

```text
A hypervisor has been detected. Features required for Hyper-V will not be displayed.
```

Windows Hyper-V or Virtualization-Based Security is active. VMware can run in this mode, but nested virtualization for the GNS3 VM may not be available.

---

## Problem C: VMware reports VT-x/EPT or AMD-V/RVI is not supported

Typical messages include:

```text
Virtualized Intel VT-x/EPT is not supported on this platform.
```

or:

```text
Feature 'hv.capable' was 0, but must be at least 0x1.
Module 'FeatureCompatLate' power on failed.
```

These errors usually mean Windows is reserving the virtualization extensions through Hyper-V, Windows Hypervisor Platform, Virtual Machine Platform, Windows Sandbox, or VBS-related security features.

### Step 1: Disable Hyper-V startup

Open **Command Prompt as Administrator** and run:

```cmd
bcdedit /set hypervisorlaunchtype off
```

Restart Windows.

To enable it again later:

```cmd
bcdedit /set hypervisorlaunchtype auto
```

Restart Windows after changing it.

### Step 2: Disable conflicting optional Windows features

Press `Win + R`, enter:

```text
optionalfeatures
```

Temporarily disable features that are active and conflict with nested virtualization, especially:

- Hyper-V
- Windows Hypervisor Platform
- Virtual Machine Platform
- Windows Sandbox

Restart Windows.

> Windows Subsystem for Linux 2, Docker Desktop, Windows Sandbox, some Android emulators, and other virtualization tools may depend on these features. Disabling them can prevent those tools from working until the features are re-enabled.

### Step 3: Check Memory Integrity only when necessary

On some Windows 11 systems, **Core isolation → Memory integrity** keeps VBS active even after Hyper-V features are disabled.

Check:

```text
Windows Security → Device security → Core isolation → Memory integrity
```

Disable Memory Integrity only when:

- nested virtualization is still unavailable after the earlier steps, and
- you understand that this reduces a Windows security protection.

Restart Windows after changing it.

Do not treat this as the first troubleshooting step.

### Step 4: Verify the hypervisor is no longer active

After restarting, run:

```cmd
systeminfo
```

The message stating that a hypervisor has been detected should no longer appear.

You can also run:

```cmd
bcdedit /enum {current}
```

Check for:

```text
hypervisorlaunchtype    Off
```

---

## 5. Final verification

After correcting the VMware and Windows settings:

1. Start VMware Workstation.
2. Start the GNS3 VM.
3. Confirm the GNS3 VM console displays:

```text
KVM support available: True
```

4. Open GNS3.
5. Confirm the GNS3 VM server status is green.
6. Open a test project.
7. Start a QEMU appliance such as OpenWrt.
8. Confirm the appliance boots normally.

A brief message such as:

```text
Waiting for http://localhost:3080
```

can be normal while the local GNS3 server initializes. Investigate only if it does not disappear or GNS3 remains disconnected.

---

## Final checklist

| Check | Expected result |
|---|---|
| BIOS/UEFI virtualization | Enabled |
| VMware Workstation | Installed and working |
| `vmrun.exe` | Found by `where vmrun` |
| GNS3 VM imported | Visible in VMware Workstation |
| Nested virtualization | Enabled in VM processor settings |
| Hyper-V/VBS conflict | Disabled when required for KVM |
| GNS3 VM console | `KVM support available: True` |
| GNS3 server status | Green |
| QEMU appliance test | Starts successfully |

---

## Important notes

- Keep hardware virtualization enabled in BIOS/UEFI.
- Disable Windows virtualization features only when they are preventing nested virtualization.
- Re-enable the Windows hypervisor with `bcdedit /set hypervisorlaunchtype auto` when you need Hyper-V-dependent software again.
- Do not manually change the GNS3 VM IP address unless you have a specific networking reason.
- Stop the GNS3 VM cleanly before changing VMware hardware settings.
