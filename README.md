# SOC Home Lab

A home lab I built to practice SOC (Security Operations Center) analyst skills.
Part of my 25-week SOC Analyst roadmap. Status: **Week 1 – Lab setup complete.**

## Lab design

```
 Host laptop (Windows 11, 16 GB RAM) running VMware Workstation Pro 17
 │
 └── VMware NAT network 192.168.46.0/24 (gateway 192.168.46.2)
      ├── Ubuntu 24.04 VM  – 192.168.46.134  (attacker / tools)
      └── Windows 11 VM    – 192.168.46.135  (victim / log source)
```

| VM | OS | RAM | CPU | Disk | Network |
|---|---|---|---|---|---|
| Ubuntu | Ubuntu 24.04 LTS | 4 GB | 2 | 20 GB | NAT |
| Windows | Windows 11 Enterprise Evaluation | 4 GB | 2 | 64 GB | NAT |

Both VMs have clean snapshots so I can reset them after each exercise.

## What I did

1. Built both VMs in VMware and connected them on one NAT network.
2. Checked IP addresses (`ip a` on Linux, `ipconfig` on Windows).
3. Tested internet access from Ubuntu (`ping google.com`, 0% packet loss).
4. Tested VM-to-VM traffic in both directions with `ping`.
5. Took snapshots (`clean-baseline`, `ping-allowed`).

## Troubleshooting (what went wrong and how I fixed it)

| Problem | Evidence | Cause | Fix |
|---|---|---|---|
| Ping Ubuntu → Windows failed | `4 transmitted, 0 received, 100% packet loss` | Windows Firewall blocks inbound ICMP by default | Added a firewall rule allowing ICMPv4 echo requests (see below) |
| VMware crashed when running both VMs | `unrecoverable error (svga) 0xc0000005 access violation` | 3D graphics acceleration enabled without VMware Tools | Turned off "Accelerate 3D graphics" on both VMs |
| Forgot Ubuntu password | Could not log in | – | Reset it from GRUB recovery mode (root shell → `passwd`) |
| Disk filling fast, ISO download stuck | Task Manager: `rsEngineSvc` writing ~200 MB/s | Bundled antivirus (RAV) | Verified file path and publisher, then uninstalled it (true positive, benign) |

Firewall rule used on Windows (admin Command Prompt):

```
netsh advfirewall firewall add rule name=AllowPing protocol=icmpv4:8,any dir=in action=allow
```

## What I learned

- Private vs public IPs, NAT, subnet mask, default gateway, MAC address
- How ping/ICMP works, packet loss, and latency
- TTL as an OS hint: Windows replies with TTL=128, Linux with TTL=64
- Reading error codes and checking processes in Task Manager
- Testing a guess against evidence before deciding

## MITRE ATT&CK links

- **T1018 – Remote System Discovery:** attackers ping hosts to find live machines. Windows blocks this by default.
- **T1562.004 – Impair Defenses: Disable or Modify System Firewall:** a new firewall rule (like the one I added) is something a SOC should alert on.

## Screenshots

**1. Ubuntu VM settings**
![Ubuntu settings](01-ubuntu-settings.png)

**2. Ubuntu IP address and internet ping**
![Ubuntu IP and ping](02-ubuntu-ip-and-ping.png)

**3. Windows VM settings**
![Windows settings](03-windows-setting.png)

**4. Ping Ubuntu → Windows (after firewall rule)**
![Ping Ubuntu to Windows](04-ping-ubuntu-to-window.png)

**5. Windows firewall rule**
![Firewall rule](05-windows-firewall-rule.png)

**6. Ping Windows → Ubuntu (TTL=64 = Linux)**
![Ping Windows to Ubuntu](06-ping-windows-to-ubuntu.png)

## Next steps

- Capture and read traffic in Wireshark
- Install Sysmon on Windows and send logs to Microsoft Sentinel
- Write KQL detections (brute force, new admin account, encoded PowerShell)
