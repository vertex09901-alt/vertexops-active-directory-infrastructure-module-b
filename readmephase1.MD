# Phase 17 — macOS VM Setup & Lab Integration (Oracle VirtualBox Edition)
## Lab Manual | VertexOps Enterprise IT Lab — Module B

**Host machine:** Windows PC
**Hypervisor:** Oracle VirtualBox
**Estimated time:** 3–4 days (macOS-on-VirtualBox takes longer to get stable than Windows/Linux VMs)
**Difficulty:** Intermediate–Advanced
**Prerequisites:** Phases 1–16 (Vertex Corp AD lab running in VirtualBox)

---

## Important context before you start

Running macOS inside VirtualBox on a Windows host is **not officially supported by Apple** (macOS is only licensed to run on Apple hardware). It works because VirtualBox can be configured to present itself as Apple-like hardware (SMC keys, EFI firmware, CPU ID spoofing), but it is more fragile than your existing Windows Server VMs. Expect some trial and error — this is normal and is itself a useful troubleshooting exercise.

**This is for personal lab/study purposes only**, the same spirit as the rest of your Vertex Corporation lab.

Two practical paths exist. **Use Path A** — it's what almost every current VirtualBox-on-Windows macOS guide uses and is far more reliable than building from a raw Apple ISO.

| Path | Method | Reliability | Recommended |
|------|--------|-------------|--------------|
| **A** | Pre-built bootable macOS VDI/VMDK image + OpenCore/Clover bootloader | High | ✅ Yes — use this |
| B | Convert official Apple installer (.app/.dmg) into ISO yourself | Low on Windows (needs a real Mac to build it) | Only if you have Mac access |

This manual covers **Path A** in full.

---

## Learning objectives

- Configure a VirtualBox VM with Apple-compatible virtual hardware (SMC/EFI tricks)
- Boot and install macOS inside VirtualBox using OpenCore
- Connect macOS to the vertex.local lab network alongside DC1, DC2, CLIENT1
- Configure hostname, static IP, and DNS so CLIENT2-MAC behaves like a managed enterprise endpoint
- Understand macOS administration tools as the macOS equivalent of what you already know on Windows Server

---

## Part A — Prerequisites on your Windows host

### A1. Confirm virtualisation is enabled

```powershell
# Run in PowerShell as Administrator
systeminfo | findstr /i "Hyper-V"
```

If Hyper-V is listed as active, **disable it** — Hyper-V and VirtualBox's macOS VT-x usage conflict and cause boot failures.

```powershell
# Disable Hyper-V (requires restart)
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
bcdedit /set hypervisorlaunchtype off
```

Restart your PC after this.

### A2. Update VirtualBox

You need **VirtualBox 7.0+** for reasonable macOS Ventura/Sonoma compatibility.

1. Download latest from https://www.virtualbox.org/wiki/Downloads
2. Also download the matching **VirtualBox Extension Pack** from the same page — required for USB 3.0 passthrough during macOS setup

### A3. Confirm CPU compatibility

```powershell
# Check your CPU supports VT-x
systeminfo | findstr /i "Virtualization"
```

Should say **"Virtualization Enabled In Firmware: Yes"**. If not, enable VT-x/AMD-V in your BIOS/UEFI settings first.

---

## Part B — Create the CLIENT2-MAC VM shell

### B1. Create the VM in VirtualBox

Open VirtualBox Manager → **New**:

| Setting | Value |
|---------|-------|
| Name | CLIENT2-MAC |
| Folder | Same folder as your other Vertex lab VMs |
| Type | Mac OS X |
| Version | macOS 12 Monterey (64-bit) — closest official option in the dropdown |
| Memory | 6144 MB (6 GB) minimum — macOS is heavier than your Windows clients |
| Hard disk | Create a virtual hard disk now → VDI → Dynamically allocated → **80 GB** |
| Processors | 4 CPUs (System → Processor tab after creation) |
| Video Memory | 128 MB (Display tab) |

### B2. Apply the Apple hardware emulation commands

Close the VM settings window. Open **Command Prompt as Administrator**, navigate to your VirtualBox install folder (usually `C:\Program Files\Oracle\VirtualBox`), and run:

```batch
cd "C:\Program Files\Oracle\VirtualBox"

VBoxManage modifyvm "CLIENT2-MAC" --cpuidset 00000001 000106e5 00100800 0098e3fd bfebfbff
VBoxManage setextradata "CLIENT2-MAC" "VBoxInternal/Devices/efi/0/Config/DmiSystemProduct" "iMac19,1"
VBoxManage setextradata "CLIENT2-MAC" "VBoxInternal/Devices/efi/0/Config/DmiSystemVersion" "1.0"
VBoxManage setextradata "CLIENT2-MAC" "VBoxInternal/Devices/efi/0/Config/DmiBoardProduct" "Mac-AA95B1DDAB278B95"
VBoxManage setextradata "CLIENT2-MAC" "VBoxInternal/Devices/smc/0/Config/DeviceKey" "ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc"
VBoxManage setextradata "CLIENT2-MAC" "VBoxInternal/Devices/smc/0/Config/GetKeyFromRealSMC" 0

REM Recommended performance/compatibility settings
VBoxManage modifyvm "CLIENT2-MAC" --cpu-profile host
VBoxManage modifyvm "CLIENT2-MAC" --firmware efi64
VBoxManage modifyvm "CLIENT2-MAC" --chipset ich9
VBoxManage modifyvm "CLIENT2-MAC" --mouse usbtablet
VBoxManage modifyvm "CLIENT2-MAC" --keyboard usb
VBoxManage modifyvm "CLIENT2-MAC" --usbxhci on
VBoxManage modifyvm "CLIENT2-MAC" --vram 128
VBoxManage modifyvm "CLIENT2-MAC" --graphicscontroller vmsvga
```

**What this does:** `cpuidset` makes the CPU report itself as Apple-compatible. The `DmiSystem*` keys make VirtualBox identify as a real iMac model. The `smc` keys provide the Apple System Management Controller key that macOS checks for at boot — without it, macOS refuses to install (a common point of failure if you skip this step).

### B3. Configure networking — two adapters, same pattern as your other lab VMs

In VM Settings → **Network**:

**Adapter 1:**
- Enable Network Adapter: ✓
- Attached to: **NAT** (gives internet access for downloads and updates)

**Adapter 2:**
- Enable Network Adapter: ✓
- Attached to: **Host-only Adapter**
- Name: the same `vboxnet0` (or whatever you used for DC1/DC2/CLIENT1)

This mirrors exactly how CLIENT1 is networked in your existing lab — NAT for internet, Host-Only for talking to DC1/DC2.

---

## Part C — Attach the bootable installer and boot

### C1. Download the OpenCore boot image and macOS base image

> ⚠️ Sourcing: search for **"OpenCore VirtualBox macOS image"** — there are well-known, actively maintained community projects (e.g. on GitHub, search "OSX-VirtualBox" or "OpenCore-Boot") that provide a ready-to-use OpenCore ISO plus a script that downloads the official macOS installer directly from Apple's own servers (not a pirated copy — it pulls straight from `swscan.apple.com`, Apple's legitimate software update servers). This is the standard, widely-documented approach. Verify the source has recent commits/activity before using it.

You'll end up with two files:
- `OpenCore-Boot.iso` — the bootloader
- A macOS installer image (built using Apple's own recovery image fetch script — typically run on the Windows host using the provided Python/PowerShell helper script that downloads directly from Apple)

### C2. Attach the boot media

VM Settings → **Storage**:

1. Controller: SATA → click the disk icon → **Add Optical Drive** → choose `OpenCore-Boot.iso`
2. Add a second SATA storage device → attach the macOS installer image (as a virtual disk, not optical, if provided as `.vdi`/`.vmdk`)
3. Ensure boot order (System → Motherboard tab) has **Optical** before **Hard Disk**

### C3. First boot

1. Start the VM
2. OpenCore boot picker appears → select the macOS installer entry
3. macOS Recovery/Installer environment loads (this can take 5–15 minutes on first boot — much slower than Windows VM boots, this is expected)
4. **Disk Utility** → select your 80GB VDI target disk → **Erase**:
   - Name: `Macintosh HD`
   - Format: **APFS**
   - Scheme: **GUID Partition Map**
5. Close Disk Utility → **Reinstall macOS** / **Install macOS [version]** → select `Macintosh HD` as the target
6. Installation proceeds and reboots several times — **each time it reboots, make sure you select the "macOS Installer" or "Macintosh HD" entry (not boot back into the installer loop) from the OpenCore picker**

### C4. Complete Setup Assistant

Once installed and booted into the new OS:

| Setup screen | Value |
|---------------|-------|
| Country/Region | Germany |
| Apple ID | Skip for now (Don't sign in) |
| Full name | Vertex Admin |
| Account name | vertexadmin |
| Password | `Vertex@Lab2024!` (record this in your lab notebook, same as DC1/CLIENT1 documentation standard) |
| Analytics | Disable (matches a locked-down enterprise baseline) |
| Screen Time | Skip |

---

## Part D — Post-install: matching your existing lab conventions

### D1. Set hostname (same convention as DC1.vertex.local, CLIENT1.vertex.local)

Open **Terminal** (Spotlight: Cmd+Space → type "Terminal"):

```bash
sudo scutil --set ComputerName "CLIENT2-MAC"
sudo scutil --set HostName "CLIENT2-MAC.vertex.local"
sudo scutil --set LocalHostName "CLIENT2-MAC"

# Confirm
scutil --get ComputerName
scutil --get HostName
```

### D2. Identify your two network interfaces

```bash
networksetup -listallhardwareports
```

You'll see two Ethernet entries — one maps to your VirtualBox NAT adapter, the other to Host-Only. Identify which is which:

```bash
# Check current IP on each — the Host-Only one will show 192.168.56.x once configured
ifconfig en0
ifconfig en1
```

### D3. Configure the Host-Only interface with a static IP (matches CLIENT1's static planning)

System Settings → Network → select the Host-Only adapter (likely listed as "Ethernet" or "Ethernet 2") → **Details → TCP/IP**:

- Configure IPv4: **Manually**
- IP Address: `192.168.56.21`
- Subnet Mask: `255.255.255.0`
- Router: `192.168.56.1`

Or via Terminal (replace `"Ethernet 2"` with whatever name `networksetup -listallnetworkservices` shows for your Host-Only adapter):

```bash
networksetup -listallnetworkservices
sudo networksetup -setmanual "Ethernet 2" 192.168.56.21 255.255.255.0 192.168.56.1
```

### D4. Point DNS at DC1

```bash
sudo networksetup -setdnsservers "Ethernet 2" 192.168.56.10
networksetup -getdnsservers "Ethernet 2"
```

### D5. Verify lab connectivity — same checks you ran for CLIENT1

```bash
ping -c 4 192.168.56.10        # DC1
ping -c 4 192.168.56.11        # DC2
ping -c 4 192.168.56.20        # CLIENT1

nslookup DC1.vertex.local
nslookup vertex.local
```

**Expected:** 0% packet loss on all three pings, nslookup resolves correctly.

**If pings fail:** check Windows Firewall on CLIENT1/DC1 allows ICMPv4 inbound:

```powershell
# Run on DC1/CLIENT1 in PowerShell as admin
netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:8,any dir=in action=allow
```

---

## Part E — Enable management tools

### E1. Enable SSH (Remote Login)

```bash
sudo systemsetup -setremotelogin on
sudo systemsetup -getremotelogin
# Expected: Remote Login: On
```

Test from CLIENT1 in PowerShell:

```powershell
ssh vertexadmin@192.168.56.21
```

### E2. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew --version
brew install wget curl git nmap htop
```

### E3. Install VirtualBox Guest Additions equivalent

Unlike Windows/Linux guests, official VirtualBox Guest Additions do **not** support macOS. This means:
- No automatic shared clipboard
- No drag-and-drop file transfer
- Display resolution may be limited to fixed options

**Practical workaround for file transfer between host and CLIENT2-MAC:** use a shared SMB folder hosted on DC1 (you'll do this properly in Phase 18), or set up a shared folder via VirtualBox's built-in "Shared Folders" feature — partial support exists for macOS guests through community-built kernel extensions, but it is unreliable. **Recommended approach: rely on the network (SCP/SMB) instead of VirtualBox shared folders for this guest.**

```bash
# File transfer example via SCP from CLIENT1 (Windows, using PowerShell's built-in OpenSSH client)
scp C:\labfiles\test.txt vertexadmin@192.168.56.21:/Users/vertexadmin/Desktop/
```

---

## Part F — Snapshot before moving on

This is the single most important habit for a fragile VM like this one.

VirtualBox Manager → right-click **CLIENT2-MAC** → **Take Snapshot**:

- Name: `Phase17-Clean-Install-Complete`
- Description: `macOS fresh install, hostname set, networked to vertex.local, SSH + Homebrew installed`

If anything breaks in later phases (macOS VMs in VirtualBox are more prone to boot issues after updates than your Windows guests), you can roll back to this point instead of reinstalling from scratch.

---

## Part G — macOS vs Windows — the quick reference

| Windows | macOS equivalent | Notes |
|---------|-------------------|-------|
| Task Manager | Activity Monitor | Cmd+Space → Activity Monitor |
| Event Viewer | Console.app | System log and crash reports |
| Device Manager | System Information | Apple menu → About This Mac → System Report |
| services.msc | launchctl | `launchctl list` |
| Disk Management | Disk Utility | Format, partition, repair disks |
| Control Panel | System Settings | Redesigned in Ventura/Sonoma |
| Registry Editor | defaults (CLI) | `defaults write/read/delete` |
| ipconfig /all | ifconfig / networksetup | `ifconfig en1` |
| nslookup | nslookup / dig | Same syntax |
| tracert | traceroute | `traceroute DC1.vertex.local` |
| C:\Windows\System32 | /usr/bin, /usr/sbin | System binaries |
| C:\Program Files | /Applications | App install location |
| Group Policy | Configuration Profiles (MDM) | `sudo profiles show -all` |
| Windows Defender | XProtect + Gatekeeper | No separate UI |
| BitLocker | FileVault | `sudo fdesetup status` |

---

## Troubleshooting common VirtualBox-macOS boot issues

### "Boot failed. Not a bootable disk" or black screen at OpenCore picker

- Confirm `--firmware efi64` was applied (Part B2)
- Confirm boot order has Optical before Hard Disk
- Confirm the OpenCore ISO is actually attached and not ejected

### VM boots but freezes at Apple logo with progress bar stuck

- Usually a CPU profile mismatch. Re-run: `VBoxManage modifyvm "CLIENT2-MAC" --cpu-profile host`
- Try reducing CPU count to 2 temporarily — some host CPUs have issues exposing 4+ cores cleanly to the cpuidset spoof

### "This version of macOS is not supported on this platform" during install

- The SMC keys (Part B2) weren't applied correctly. Re-run those two `setextradata` SMC lines exactly as shown — typos here are the most common cause of this specific error.

### No internet inside macOS installer

- NAT adapter (Adapter 1) may not be set correctly, or Intel PRO/1000 network adapter type works better than the default for macOS guests:

```batch
VBoxManage modifyvm "CLIENT2-MAC" --nictype1 82545EM
```

### Extremely slow performance / high host CPU usage

- Confirm Hyper-V is disabled on the Windows host (Part A1) — this is the #1 cause of poor macOS-on-VirtualBox performance on Windows
- Confirm VT-x is enabled in BIOS, not just reported by VirtualBox

---

## Lab verification checklist

Before moving to Phase 18, confirm:

- [ ] CLIENT2-MAC boots reliably from a cold start (test by restarting the VM twice)
- [ ] Hostname is `CLIENT2-MAC.vertex.local`
- [ ] Static IP `192.168.56.21` on the Host-Only adapter
- [ ] DNS set to `192.168.56.10` (DC1)
- [ ] `ping DC1.vertex.local` — 0% loss
- [ ] `ping CLIENT1.vertex.local` — 0% loss
- [ ] `nslookup vertex.local` resolves correctly
- [ ] SSH works from CLIENT1 to CLIENT2-MAC
- [ ] Homebrew installed
- [ ] Snapshot `Phase17-Clean-Install-Complete` taken
- [ ] All steps and any errors you hit documented with screenshots in your GitHub wiki — **document the troubleshooting, not just the success.** Recruiters reading your wiki will see that you can solve problems, not just follow a guide.

---
