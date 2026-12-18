# Home SOC Lab: Raspberry Pi 5 + Wazuh + Suricata + Sysmon

A small security operations center built on a Raspberry Pi 5 (8 GB). The Pi runs a SIEM (Wazuh) and an intrusion detection system (Suricata), and my Windows PC sends its activity logs to it through a Wazuh agent and Sysmon. I then attacked my own lab and investigated what was detected.

> All testing was done against my own devices on my own network.

## Architecture

```mermaid
flowchart LR
    PC["Windows PC<br/>10.0.0.19<br/>Sysmon + Wazuh agent"]
    subgraph Pi["Raspberry Pi 5 (soc-pi) - 10.0.0.30"]
        SUR["Suricata IDS<br/>53,753 ET Open rules"]
        AUTH["SSH auth log"]
        WM["Wazuh manager"]
        WI["Wazuh indexer"]
        WD["Wazuh dashboard"]
        SUR -->|eve.json| WM
        AUTH -->|auth.log| WM
        WM --> WI --> WD
    end
    PC -->|"agent logs (TCP 1514)"| WM
    PC -.->|"attacks: Nmap scan, SSH brute force"| Pi
```

| Component | Role | Where |
|---|---|---|
| Wazuh 4.14.11 (all-in-one) | SIEM: collects, analyzes and stores logs; dashboard | Pi |
| Suricata | Network IDS on `eth0`, ET Open ruleset | Pi |
| Wazuh agent 4.14.11 | Sends Windows and Sysmon logs to the Pi | PC |
| Sysmon (SwiftOnSecurity config) | Detailed Windows process, file and network logging | PC |

## Build steps

### Part A: Set up the Pi
- Raspberry Pi OS (64-bit, Debian 13), hostname `soc-pi`, SSH enabled, wired Ethernet.
- `sudo apt update && sudo apt full-upgrade -y`
- `sudo apt install -y curl rsyslog`. rsyslog creates `/var/log/auth.log`, which newer Pi OS versions don't by default.

### Part B: Wazuh (SIEM)
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```
- Limited the indexer's Java heap to 2 GB in `/etc/wazuh-indexer/jvm.options` (`-Xms2g` / `-Xmx2g`) so the Pi keeps memory for everything else.
- Dashboard at `https://soc-pi.local`.

### Part C: Suricata (IDS)
```bash
sudo apt install -y suricata
sudo suricata-update
```
- `HOME_NET: "[10.0.0.0/24]"`, `af-packet` interface `eth0`, `default-rule-path: /var/lib/suricata/rules`. See [`configs/suricata.yaml.snippet`](configs/suricata.yaml.snippet).
- Verified detection: `curl http://testmyids.com` triggers `GPL ATTACK_RESPONSE id check returned root` (SID 2100498).

### Part D: Send Pi logs into Wazuh
Added Suricata's `eve.json` and `/var/log/auth.log` to the manager config. See [`configs/ossec-manager.conf.snippet`](configs/ossec-manager.conf.snippet).

### Part E: Connect the Windows PC
- Installed Sysmon with the SwiftOnSecurity config: `sysmon64.exe -accepteula -i sysmonconfig-export.xml`
- Installed the Wazuh agent pointed at `10.0.0.30` and added the Sysmon event channel. See [`configs/ossec-agent.conf.snippet`](configs/ossec-agent.conf.snippet).

### Part F: Attack the lab and detect it

| # | Exercise | Command (from the PC) | Detected by | MITRE ATT&CK | Write-up |
|---|---|---|---|---|---|
| 1 | Port scan | `nmap -A 10.0.0.30` | Suricata | T1046 Network Service Discovery | [01-port-scan](writeups/01-port-scan.md) |
| 2 | SSH brute force | 10 logins as `fakeuser` | Wazuh sshd rules | T1110 Brute Force | [02-ssh-brute-force](writeups/02-ssh-brute-force.md) |
| 3 | Account discovery | `whoami /all`, `net user` | **Custom Wazuh rules** on Sysmon | T1033, T1087 | [03-discovery-commands](writeups/03-discovery-commands.md) |

## Custom detection rules

Wazuh's default rules didn't alert on `whoami` or `net user`, so I wrote two rules on top of Sysmon process-creation events. See [`rules/local_rules.xml`](rules/local_rules.xml).

| Rule ID | Detects | Level | MITRE |
|---|---|---|---|
| 100100 | `whoami.exe` executed | 8 | T1033 |
| 100101 | `net.exe` / `net1.exe` with `user` | 8 | T1087 |

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| `wazuh-install.sh: syntax error near unexpected token newline` | The `4.x` download URL now returns an XML "Access Denied" page | Download from the versioned path `packages.wazuh.com/4.14/` |
| `wazuh-indexer` wouldn't start | Stray text (`XX`) on line 2 of `jvm.options`. Found it with `journalctl -u wazuh-indexer` | Removed the line and restarted |
| Dashboard login failed | Indexer was down, so the dashboard couldn't check credentials | Fixed the indexer, then restarted the manager and dashboard |
| No Suricata test alert | `testmynids.org` expired and now serves a parked page | Used `testmyids.com` instead |
| `wazuh-manager` wouldn't restart | Malformed XML after editing `ossec.conf` | Rebuilt the `<localfile>` blocks and validated the XML before restarting |
| `whoami` / `net user` not alerting | No default rule for these commands | Wrote custom rules 100100 and 100101 |

## Hardening findings

The Nmap scan showed two services on the Pi that the lab doesn't need:

| Port | Service | Action |
|---|---|---|
| 111/tcp | rpcbind | Disable: `sudo systemctl disable --now rpcbind rpcbind.socket` |
| 5900/tcp | VNC remote desktop | Disable unless needed (Raspberry Pi Configuration → Interfaces → VNC) |

## Screenshots

Stored in [`screenshots/`](screenshots/): the dashboard overview, each detection, and the MITRE ATT&CK view.

## Next steps
- Pi as its own Wi-Fi access point (SOC-LAB) so Suricata sees all traffic from lab devices
- Pi-hole DNS logging with a custom Wazuh decoder
- Real-time alert notifications to Discord or Slack
