# Investigation 03: Account discovery on the Windows PC (detection gap closed with custom rules)

| | |
|---|---|
| **Date** | 2026-12-18 |
| **Host** | Windows PC (Wazuh agent "lab-pc", 001) |
| **Techniques** | T1033 System Owner/User Discovery, T1087 Account Discovery |
| **Detected by** | Sysmon Event ID 1 → Wazuh custom rules 100100 and 100101 |

## What happened
I ran two commands attackers commonly use right after getting access to a machine:

```
whoami /all
net user
```

They reveal the current user, its groups and privileges, and every local account (including `Administrator`).

## Detection gap
Sysmon recorded both commands, but **Wazuh raised no alert**: its default ruleset doesn't flag plain `whoami` or `net user`. An attacker's first discovery steps would have gone unnoticed.

## Fix: custom rules
I wrote two rules on top of Sysmon process-creation events ([`../rules/local_rules.xml`](../rules/local_rules.xml)):

- **100100**: `whoami.exe` executed (level 8, T1033)
- **100101**: `net.exe` or `net1.exe` with `user` in the command line (level 8, T1087)

Validated with `wazuh-analysisd -t`, restarted the manager, and ran the commands again.

## What fired after the fix
<!-- Fill in from Wazuh: Threat Hunting → Events, agent lab-pc (001), search "Discovery" -->
- *Discovery: whoami run by LAB-PC\analyst*
- *Discovery: net user run by LAB-PC\analyst*
- Screenshot: `../screenshots/03-discovery-commands.png`

## Lessons
- Collecting logs isn't the same as detecting: the data was there, but nothing looked at it.
- Testing detections by simulating real attacker behaviour is how gaps like this get found.
- In production these rules would need tuning, since admins run `whoami` legitimately. For example, raise severity only when the parent process is unusual, such as Office apps or scripts.
