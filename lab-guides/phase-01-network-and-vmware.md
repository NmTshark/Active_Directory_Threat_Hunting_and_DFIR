# Phase 01 - VMware Network and Lab Preparation

## 1. Phase Objective

This phase prepares the isolated VMware network environment for the **Active Directory Threat Detection Lab with Splunk**.

The goal of this phase is to ensure all virtual machines are placed in the same isolated Host-only network, use stable static IP addresses, and can communicate with each other before Active Directory, Splunk log forwarding, and detection use cases are configured.

At the end of this phase, the lab should have:

- A dedicated Host-only VMware network.
- Static IP addresses for the main lab machines.
- Network connectivity between DC01 and SPLUNK-SRV.
- A safe rule for using NAT only when downloading tools.
- Baseline validation commands and screenshots for GitHub/report evidence.

---

## 2. Current Lab Topology

```text
VMware Host-only Network
Subnet: 192.168.28.0/24

+--------------------------------------------------+
| DC01 - Windows Server 2019                       |
| Role: Domain Controller + DNS + Log Source       |
| Hostname: DC01                                   |
| IP: 192.168.28.10                                |
| DNS: 127.0.0.1                                   |
+--------------------------+-----------------------+
                           |
                           |
                           v
+--------------------------------------------------+
| SPLUNK-SRV - Ubuntu + Splunk Enterprise          |
| Hostname: tshark                                 |
| Role: Splunk Enterprise Server                   |
| IP: 192.168.28.20                                |
| Splunk Web: http://192.168.28.20:8000            |
| Splunk Receiving Port: 9997                      |
+--------------------------------------------------+

Future workstations:

+--------------------------------------------------+
| WIN10-LILY                                       |
| Role: Domain Workstation                         |
| Planned IP: 192.168.28.11                        |
| DNS: 192.168.28.10                               |
+--------------------------------------------------+

+--------------------------------------------------+
| WIN10-MARKUS                                     |
| Role: Domain Workstation                         |
| Planned IP: 192.168.28.12                        |
| DNS: 192.168.28.10                               |
+--------------------------------------------------+
```

---

## 3. IP Address Plan

| Machine | OS | Role | IP Address | DNS |
|---|---|---|---|---|
| DC01 | Windows Server 2019 | Domain Controller, DNS Server, Windows log source | `192.168.28.10/24` | `127.0.0.1` |
| SPLUNK-SRV | Ubuntu | Splunk Enterprise Server | `192.168.28.20/24` | `192.168.28.10`, optional `8.8.8.8` |
| WIN10-LILY | Windows 10 | Domain workstation | `192.168.28.11/24` | `192.168.28.10` |
| WIN10-MARKUS | Windows 10 | Domain workstation | `192.168.28.12/24` | `192.168.28.10` |

Current confirmed machines:

```text
DC01        = 192.168.28.10
SPLUNK-SRV  = 192.168.28.20
```

---

## 4. VMware Network Mode

The lab uses **Host-only networking**.

This keeps the Active Directory lab isolated from the Internet and from external networks. NAT should only be enabled temporarily when downloading required tools such as:

- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- Sysmon configuration
- VMware Tools / open-vm-tools
- Basic Ubuntu packages

After downloads are completed, NAT should be disabled and all lab traffic should stay inside the Host-only network.

Recommended VMware setting:

```text
VM Settings
→ Network Adapter
→ Host-only
```

Or, if using a custom VMnet:

```text
VM Settings
→ Network Adapter
→ Custom: VMnetX
```

Both DC01 and SPLUNK-SRV must use the same Host-only network.

---

## 5. Windows Server 2019 Network Configuration

DC01 uses the following static network configuration:

```text
Hostname: DC01
IPv4 Address: 192.168.28.10
Subnet Mask: 255.255.255.0
Default Gateway: empty
DNS Server: 127.0.0.1
```

PowerShell commands used to configure DC01:

```powershell
Remove-NetIPAddress -InterfaceAlias "Ethernet0" -AddressFamily IPv4 -Confirm:$false

New-NetIPAddress `
 -InterfaceAlias "Ethernet0" `
 -IPAddress 192.168.28.10 `
 -PrefixLength 24

Set-DnsClientServerAddress `
 -InterfaceAlias "Ethernet0" `
 -ServerAddresses 127.0.0.1
```

Validation commands on DC01:

```powershell
ipconfig /all
hostname
whoami
ping 192.168.28.20
Test-NetConnection 192.168.28.20 -Port 8000
Test-NetConnection 192.168.28.20 -Port 9997
```

Expected results:

```text
IPv4 Address: 192.168.28.10
DNS Servers: 127.0.0.1
Ping to 192.168.28.20: successful
TcpTestSucceeded for port 8000: True
TcpTestSucceeded for port 9997: True
```

---

## 6. Ubuntu Splunk Server Network Configuration

SPLUNK-SRV uses the following static network configuration:

```text
Hostname: tshark
IPv4 Address: 192.168.28.20
Subnet Mask: 255.255.255.0
Splunk Web Port: 8000
Splunk Receiving Port: 9997
```

Ubuntu network interface:

```text
ens33
```

Commands used to set a static IP with NetworkManager:

```bash
nmcli connection show --active

CON=$(nmcli -t -f NAME,DEVICE connection show --active | grep ens33 | cut -d: -f1)

echo "Active connection: $CON"

sudo nmcli connection modify "$CON" ipv4.addresses 192.168.28.20/24
sudo nmcli connection modify "$CON" ipv4.method manual
sudo nmcli connection modify "$CON" ipv4.dns "192.168.28.10 8.8.8.8"
sudo nmcli connection modify "$CON" ipv6.method ignore

sudo nmcli connection down "$CON"
sudo nmcli connection up "$CON"
```

Validation commands on Ubuntu:

```bash
ip a
hostname -I
ping -c 4 192.168.28.10
sudo /opt/splunk/bin/splunk status --run-as-root
sudo ss -tulnp | grep -E "8000|9997"
sudo /opt/splunk/bin/splunk display listen --run-as-root
```

Expected results:

```text
Ubuntu IP: 192.168.28.20
Ping to DC01 192.168.28.10: successful
Splunk Web: listening on 8000
Splunk receiving port: listening on 9997
```

---

## 7. Splunk Network Ports

| Port | Protocol | Direction | Purpose |
|---|---|---|---|
| `8000` | TCP | Browser → Splunk Server | Splunk Web UI |
| `9997` | TCP | Universal Forwarder → Splunk Server | Log forwarding |
| `8089` | TCP | Local Splunk management | Splunk management service |

Current Splunk Web URL:

```text
http://192.168.28.20:8000
```

Current receiving endpoint:

```text
192.168.28.20:9997
```

---

## 8. Firewall Status

Ubuntu UFW status:

```bash
sudo ufw status
```

Current status:

```text
Status: inactive
```

Since UFW is inactive, it is not blocking Splunk traffic.

If UFW is enabled in the future, allow the required Splunk ports:

```bash
sudo ufw allow 8000/tcp
sudo ufw allow 9997/tcp
sudo ufw reload
sudo ufw status
```

---

## 9. Connectivity Validation

### 9.1 Test from DC01 to SPLUNK-SRV

Run on DC01:

```powershell
ping 192.168.28.20
Test-NetConnection 192.168.28.20 -Port 8000
Test-NetConnection 192.168.28.20 -Port 9997
```

Expected result:

```text
Ping successful
TcpTestSucceeded : True for port 8000
TcpTestSucceeded : True for port 9997
```

### 9.2 Test from SPLUNK-SRV to DC01

Run on Ubuntu:

```bash
ping -c 4 192.168.28.10
```

Expected result:

```text
4 packets transmitted, 4 received
```

---

## 10. Current Verified Status

The following items have been completed and verified:

```text
[OK] VMware Host-only network is being used.
[OK] DC01 static IP configured: 192.168.28.10.
[OK] Ubuntu Splunk static IP configured: 192.168.28.20.
[OK] DC01 can reach SPLUNK-SRV.
[OK] SPLUNK-SRV can reach DC01.
[OK] Splunk Web is available on port 8000.
[OK] Splunk receiving port 9997 is enabled.
[OK] UFW is inactive and not blocking traffic.
[OK] Splunk Universal Forwarder on DC01 can connect to 192.168.28.20:9997.
```

---

## 11. Evidence to Capture

The following screenshots should be saved for the report and GitHub repository:

```text
screenshots/topology/
screenshots/splunk-setup/
screenshots/forwarder/
screenshots/log-ingestion/
```

Recommended screenshots:

1. VMware Network Adapter showing Host-only mode for DC01.
2. VMware Network Adapter showing Host-only mode for SPLUNK-SRV.
3. DC01 `ipconfig /all` showing `192.168.28.10`.
4. Ubuntu `ip a` showing `192.168.28.20`.
5. DC01 `Test-NetConnection 192.168.28.20 -Port 9997` showing `TcpTestSucceeded : True`.
6. Ubuntu `ss -tulnp | grep -E "8000|9997"` showing Splunk ports.
7. Splunk Web opened at `http://192.168.28.20:8000`.

---

## 12. Troubleshooting

### Problem: DC01 cannot ping Ubuntu Splunk

Check:

```powershell
ipconfig /all
ping 192.168.28.20
```

On Ubuntu:

```bash
ip a
hostname -I
```

Possible causes:

```text
- DC01 and Ubuntu are not on the same VMware network.
- One VM is using NAT while the other is using Host-only.
- Ubuntu IP is still DHCP instead of static 192.168.28.20.
- Windows firewall or network profile issue.
```

Fix:

```text
- Set both VMs to the same Host-only or Custom VMnet.
- Recheck static IP addresses.
- Restart the network adapter or reboot both VMs.
```

---

### Problem: DC01 can ping Splunk but port 9997 fails

Check on Ubuntu:

```bash
sudo ss -tulnp | grep 9997
sudo /opt/splunk/bin/splunk display listen --run-as-root
```

If port 9997 is not listening:

```bash
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:Splunk@12345 --run-as-root
sudo /opt/splunk/bin/splunk restart --run-as-root
```

Then test again on DC01:

```powershell
Test-NetConnection 192.168.28.20 -Port 9997
```

---

### Problem: Splunk Web cannot open

Check on Ubuntu:

```bash
sudo /opt/splunk/bin/splunk status --run-as-root
sudo ss -tulnp | grep 8000
```

If Splunk is stopped:

```bash
sudo /opt/splunk/bin/splunk start --accept-license --answer-yes --run-as-root
```

Open again:

```text
http://192.168.28.20:8000
```

---

### Problem: Ubuntu changed IP after reboot

Check:

```bash
hostname -I
ip a
```

If IP is not `192.168.28.20`, reapply NetworkManager static IP settings:

```bash
nmcli connection show --active

CON=$(nmcli -t -f NAME,DEVICE connection show --active | grep ens33 | cut -d: -f1)

sudo nmcli connection modify "$CON" ipv4.addresses 192.168.28.20/24
sudo nmcli connection modify "$CON" ipv4.method manual
sudo nmcli connection modify "$CON" ipv4.dns "192.168.28.10 8.8.8.8"
sudo nmcli connection modify "$CON" ipv6.method ignore

sudo nmcli connection down "$CON"
sudo nmcli connection up "$CON"
```

---

## 13. Phase 01 Checklist

```text
[OK] VMware Host-only network selected.
[OK] Lab subnet identified as 192.168.28.0/24.
[OK] DC01 assigned static IP 192.168.28.10.
[OK] SPLUNK-SRV assigned static IP 192.168.28.20.
[OK] DC01 can ping SPLUNK-SRV.
[OK] SPLUNK-SRV can ping DC01.
[OK] Splunk Web reachable on port 8000.
[OK] Splunk receiver reachable on port 9997.
[OK] UFW checked.
[OK] Validation commands documented.
[OK] Evidence screenshots planned.
```

---

## 14. Phase Result

Phase 01 is completed successfully.

The lab now has a stable Host-only network foundation for the next phases:

```text
Phase 02 - Domain Controller Setup
Phase 03 - Splunk Server Setup
Phase 04 - Windows Logging
Phase 05 - Splunk Universal Forwarder Setup
Phase 06 - Log Ingestion Validation
```

Current confirmed network baseline:

```text
DC01        192.168.28.10
SPLUNK-SRV  192.168.28.20
Domain      cerulean.local
Splunk Web  http://192.168.28.20:8000
Receiver    192.168.28.20:9997
```