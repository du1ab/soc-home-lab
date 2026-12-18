# Investigation 01: Port scan against the SOC Pi

| | |
|---|---|
| **Date** | 2026-12-18 |
| **Attacker** | Windows PC, 10.0.0.19 |
| **Target** | soc-pi, 10.0.0.30 |
| **Technique** | T1046 Network Service Discovery |
| **Detected by** | Suricata (ET Open rules), forwarded to Wazuh |

## What happened
From the PC I ran a full service and OS detection scan against the Pi:

```
nmap -A 10.0.0.30
```

The scan finished in 42 seconds and found four open ports:

| Port | Service | Expected? |
|---|---|---|
| 22/tcp | OpenSSH 10.0p2 (Debian) | Yes, admin access |
| 111/tcp | rpcbind | **No** |
| 443/tcp | Wazuh dashboard | Yes |
| 5900/tcp | VNC (protocol 3.8) | **No** |

## What fired
<!-- Fill in from Wazuh: Threat Hunting → Events, agent soc-pi (000), search "suricata" -->
- Alert(s):
- Source IP: 10.0.0.19
- Screenshot: `../screenshots/01-port-scan.png`

## Investigation
1. Confirmed the source (10.0.0.19) is my own PC and the activity matches the scan I ran.
2. Compared the open ports to what the lab needs: SSH and the dashboard.
3. Identified two unnecessary exposed services: rpcbind and VNC.

## Response
- In a real incident from an unknown IP, I would block the source at the firewall and check for follow-up login attempts.
- Hardening: disable rpcbind (`sudo systemctl disable --now rpcbind rpcbind.socket`) and VNC to reduce the attack surface.
