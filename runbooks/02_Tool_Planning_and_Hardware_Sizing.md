# Runbook 0.2: Tool Planning, Ground Zero Hardware Sizing & Monitoring Footprints

Season 0 | Episode 0.2 | Cross-OS (Windows, macOS, Linux) | Build | Instrument | Break-Fix | Harden

> "You do NOT need a $5,000 blinking server rack in your basement to build real enterprise IT infrastructure skills. Start with the computer you already have, only power on the modules you are actively building, and let Proxmox snapshots do the heavy lifting." - APTLee

## 1. Ground Zero Accessibility Standard

| Component | Ground Zero Entry (Start Today) | Comfort Lab | Studio Rig (4K Recording) |
| :--- | :--- | :--- | :--- |
| CPU | 4 Cores (VT-x / AMD-V) | 8-12 Cores | Dual Xeon / EPYC (Dell PowerEdge) |
| RAM | 16 GB - 32 GB (4-8 GB active per module) | 64 GB DDR4/DDR5 | 128 GB+ ECC RAM |
| Storage | 500 GB SSD (NVMe or SATA) | 1 TB NVMe + 1 TB Backup | Dual NVMe ZFS Mirror + PBS |
| Network | 1 Standard Ethernet Port (no switch required) | 1-2 Gigabit Ethernet | Dual 1GbE / 10GbE NICs |

**Studio Rig Transparency:** On stream, APTLee runs a Dell PowerEdge server purely as a 4K recording and streaming workstation with extra headroom. The Proxmox VE 8.x and pfSense software running on screen is 100% identical to what runs on a consumer desktop or used Mini-PC.

## 2. Incremental Lab Pacing (Fitting in 16 GB RAM)

- Module A (Networking & Firewall): pfSense (2 GB) + Ubuntu Test VM (1 GB) = ~3 GB
- Module B (Active Directory): pfSense (2 GB) + Windows DC (4 GB) + Win 11 Client (4 GB) = ~10 GB
- Module C (Monitoring & Telemetry): pfSense (2 GB) + Log/Metrics Stack (6-8 GB) + Client VM (2-4 GB) = ~10-14 GB
- Module D (Isolated Test Sandbox): pfSense (2 GB) + 1-2 Break-Fix VMs (4-6 GB) = ~6-8 GB

## 3. Hardening (Lock It Down - Production Mindset)

1. **Lock Down UEFI/BIOS & Disable Unused Boot Devices Post-Install:** Set a BIOS/UEFI Admin Password and set internal SSD as Boot Option #1 after installing Proxmox.
2. **Enable Hardware Memory Isolation (VT-d / AMD-Vi IOMMU):** Enable alongside VT-x / SVM in BIOS/UEFI.
3. **Isolate Out-of-Band Management (iDRAC / iLO / IPMI):** For enterprise servers, change default credentials immediately, disable Telnet/SNMPv1-v2, and lock strictly to VLAN 10 (`10.10.10.0/24`).
4. **Encrypt Your Admin Workstation Disk (BitLocker / FileVault / LUKS):**
   ```powershell
   # Windows (PowerShell Administrator):
   Get-BitLockerVolume -MountPoint C: | Select-Object MountPoint, ProtectionStatus, EncryptionPercentage
   ```
   ```bash
   # macOS:
   fdesetup status

   # Linux:
   lsblk -o NAME,TYPE,FSTYPE,MOUNTPOINT | grep -E "crypt|NAME"
   ```

## 4. 4-Check Lab Verification (Trust, But Verify)

### Check 1: Verify CPU Core Count (>= 4 Cores)
```powershell
# Windows (PowerShell):
$c=(Get-CimInstance Win32_Processor).NumberOfCores; if ($c -ge 4) { "[PASS] $c CPU cores detected" } else { "[FAIL] Only $c cores" }
```
```bash
# macOS:
c=$(sysctl -n hw.physicalcpu); [ "$c" -ge 4 ] && echo "[PASS] $c CPU cores detected" || echo "[FAIL] Only $c cores"

# Linux:
c=$(nproc); [ "$c" -ge 4 ] && echo "[PASS] $c CPU threads detected" || echo "[FAIL] Only $c threads"
```

### Check 2: Verify Total Physical RAM (>= 16 GB)
```powershell
# Windows (PowerShell):
$r=[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1GB); if ($r -ge 16) { "[PASS] ${r}GB RAM detected" } else { "[FAIL] Only ${r}GB RAM" }
```
```bash
# macOS:
r=$(( $(sysctl -n hw.memsize) / 1073741824 )); [ "$r" -ge 16 ] && echo "[PASS] ${r}GB RAM detected" || echo "[FAIL] Only ${r}GB RAM"

# Linux:
r=$(free -g | awk '/^Mem:/{print $2}'); [ "$r" -ge 15 ] && echo "[PASS] ~${r}GB RAM detected" || echo "[FAIL] Only ${r}GB RAM"
```

### Check 3: Verify Hardware Virtualization Support (VT-x / AMD-V)
```powershell
# Windows (PowerShell):
Get-CimInstance Win32_Processor | Select-Object Name, VirtualizationFirmwareEnabled
```
```bash
# macOS:
sysctl -n kern.hv_support | grep -q "^1$" && echo "[PASS] Hardware Hypervisor framework supported" || echo "[FAIL] Virtualization not supported"

# Linux:
grep -cE '(vmx|svm)' /proc/cpuinfo | awk '{if($1>0) print "[PASS] VT-x/AMD-V flags present on "$1" threads"; else print "[FAIL] Virtualization disabled"}'
```

### Check 4: Verify SSD Storage & Wired Ethernet Adapter
```powershell
# Windows (PowerShell):
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, @{N='SizeGB';E={[math]::Round($_.Size/1GB,0)}}; Get-NetAdapter | Where-Object {$_.Status -eq 'Up'} | Select-Object Name, LinkSpeed
```
```bash
# macOS:
diskutil info / | grep -E "Solid State|Disk Size|Container Free Space"; networksetup -listallhardwareports | grep -A 1 "Ethernet"

# Linux:
lsblk -d -o NAME,ROTA,SIZE,MODEL && ip -br link show
```
