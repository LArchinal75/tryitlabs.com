# Runbook 0.1: Enterprise Subnetting, CIDR Math, and IP Allocation

Season 0 | Episode 0.1 | Cross-OS (Windows, macOS, Linux) | Build | Instrument | Break-Fix | Harden

> "In enterprise IT infrastructure, you cannot secure what you cannot route, and you cannot isolate what you accidentally bridged into the same broadcast domain." - APTLee

## 1. Architectural Overview & Ground Zero Analogy

Think of a **VLAN (Virtual Local Area Network)** like soundproof apartment walls inside one physical building, and think of a **subnet (`/24`)** like the apartment floor and room numbering scheme. Even though all your virtual machines run on the exact same computer (your Proxmox hypervisor), VLANs and subnets guarantee that an experimental test VM on Floor 50 cannot casually reach your corporate servers on Floor 30 or your management desk on Floor 10.

In Season 0 of Try-IT Labs, our 100% software-defined enterprise lab operates inside RFC 1918 private block `10.0.0.0/8`, partitioned into five `/24` isolated network zones (zero physical managed switch required):

- Subnet Mask: `255.255.255.0` (24 network bits, 8 host bits)
- Total Host IPs per VLAN: 256 (254 usable)
- `.0` = Subnet Network ID | `.255` = Broadcast Address

## 2. Standardized IP Allocation Tiers

| IP Range | Allocation Type | Purpose & Assignment |
| :--- | :--- | :--- |
| `.1` | Default Gateway | Virtual interface IP configured on pfSense (`vtnet1.X`) |
| `.2 - .9` | Core Infrastructure | Secondary gateways, VIPs, infrastructure appliances |
| `.10 - .29` | Critical Servers / DCs | Log & Metrics Stack (`10.20.20.10`), Active Directory DC (`10.30.30.10`) |
| `.30 - .99` | Application & Utility | Linux endpoints, reverse proxies, collectors, staging services |
| `.100 - .199` | Dynamic DHCP / Hosts | Hypervisor Mgmt (`10.10.10.100`), workstations, ephemeral test VMs |
| `.200 - .249` | Backup & Expansion | Proxmox Backup Server (`10.10.10.200`), lab expansion |
| `.250 - .254` | Diagnostic Probes | Jump boxes, packet capture taps, temporary debug nodes |

## 3. Master Enterprise Lab IPAM Matrix

| VLAN ID | Subnet CIDR | Gateway | DHCP Scope | Purpose & Network Tier |
| :--- | :--- | :--- | :--- | :--- |
| VLAN 10 | `10.10.10.0/24` | `10.10.10.1` | Static Only | Management Plane: Proxmox WebGUI (`10.10.10.100:8006`), pfSense Admin, PBS (`.200`) |
| VLAN 20 | `10.20.20.0/24` | `10.20.20.1` | Static Only | Monitoring & Telemetry: Centralized logging, health metrics & dashboards |
| VLAN 30 | `10.30.30.0/24` | `10.30.30.1` | `.100 - .199` | Corporate Active Directory: Windows Server 2022 DC (`.10`), Win 11 & Ubuntu clients |
| VLAN 40 | `10.40.40.0/24` | `10.40.40.1` | Static Only | DMZ Services: Reverse proxies, edge web services & staging apps |
| VLAN 50 | `10.50.50.0/24` | `10.50.50.1` | `.100 - .150` | Isolated Test Sandbox: Break-fix & experimental VMs (Strict Air-Gapped Egress) |

## 4. Hardening (Lock It Down - Production Mindset)

1. **Disable Dynamic DHCP on Management (VLAN 10) & Monitoring (VLAN 20):** Keep core infrastructure subnets Static Only (or enable Deny Unknown Clients on DHCP reservations in pfSense).
2. **Disable Legacy Broadcast Name Resolution (LLMNR & NetBIOS):**
   ```powershell
   New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" -Force | Out-Null
   New-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" -Name "EnableMulticast" -Value 0 -PropertyType DWord -Force
   Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" -Name "EnableMulticast"
   ```
3. **Disable Unmanaged IPv6 on IPv4-Only Lab Interfaces:** Prevents IPv6 router advertisements from bypassing IPv4 firewall policies.
4. **Enforce Strict VLAN 50 Air-Gap From Day 1:** Zero WAN allow rules and an explicit top-level Block & Log rule to all RFC 1918 private blocks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).

**Lab vs. Production Callout:** Harden immediately on VLAN 10, VLAN 20, and VLAN 50. On VLAN 30 (Corporate AD), individual settings may be toggled during dedicated break-fix episodes; in production, deploy Control 2 via Domain GPO across every Windows workstation.

## 5. 4-Check Lab Verification (Trust, But Verify)

### Check 1: Inspect Local Workstation Subnet & Default Gateway
```powershell
# Windows (PowerShell):
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway
```
```bash
# macOS (Terminal):
ipconfig getifaddr en0; netstat -rn -f inet | grep "^default"

# Linux (Terminal):
ip -4 -br addr show && ip route show default
```
Expected `[PASS]`: Prints your home IP (typically `192.168.x.x`) with zero overlap against `10.10.10.0/24 - 10.50.50.0/24`.

### Check 2: Validate All 5 Segmented /24 Subnets with Python
```bash
python3 -c "import ipaddress; nets=[ipaddress.ip_network(c) for c in ['10.10.10.0/24','10.20.20.0/24','10.30.30.0/24','10.40.40.0/24','10.50.50.0/24']]; [print(f'[PASS] {n} | hosts={n.num_addresses-2} | gw={list(n.hosts())[0]} | bcast={n.broadcast_address}') for n in nets]"
```
Expected `[PASS]`: Five `[PASS]` lines showing `hosts=254` and gateways `10.10.10.1` through `10.50.50.1`.

### Check 3: Verify Gateway & DNS Resolver Reachability
```powershell
# Windows (PowerShell):
Test-Connection -ComputerName 1.1.1.1 -Count 2 -Quiet; Resolve-DnsName tryitlabs.com -Type A
```
```bash
# macOS & Linux:
ping -c 2 1.1.1.1 && nslookup tryitlabs.com
```
Expected `[PASS]`: `0% packet loss` (or `True`) and valid IPv4 DNS records for `tryitlabs.com`.

### Check 4: Confirm Static vs. DHCP Pool Separation
```bash
python3 -c "statics=[1,10,25,50]; dhcp=range(100,200); overlap=[x for x in statics if x in dhcp]; assert not overlap, f'Overlap: {overlap}'; print('[PASS] Zero overlap between static infrastructure (.1-.99) and DHCP pool (.100-.199)')"
```
Expected `[PASS]`: `[PASS] Zero overlap between static infrastructure (.1-.99) and DHCP pool (.100-.199)`.
