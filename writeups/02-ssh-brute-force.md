# Investigation 02: SSH brute force against the SOC Pi

| | |
|---|---|
| **Date** | 2026-12-18 |
| **Attacker** | Windows PC, 10.0.0.19 |
| **Target** | soc-pi, 10.0.0.30, SSH port 22 |
| **Technique** | T1110 Brute Force |
| **Detected by** | Wazuh sshd rules on `/var/log/auth.log` |

## What happened
From the PC I made 10 rapid SSH login attempts as a user that doesn't exist:

```powershell
1..10 | ForEach-Object { ssh -o BatchMode=yes fakeuser@10.0.0.30 exit }
```

All 10 were refused (`Permission denied (publickey,password)`). Each one left a line in the Pi's auth log:

```
Invalid user fakeuser from 10.0.0.19 port <port>
```

## What fired
<!-- Fill in from Wazuh: Threat Hunting → Events, agent soc-pi (000), search "fakeuser" -->
- Per-attempt alert: *sshd: Attempt to login using a non-existent user* (rule 5710)
- Correlated alert: *sshd: brute force trying to get access to the system* (rule 5712)
- Screenshot: `../screenshots/02-ssh-brute-force.png`

## Investigation
1. Grouped the failed logins by source IP: all came from 10.0.0.19 within a few seconds.
2. Checked whether any attempt succeeded: none did.
3. The username `fakeuser` doesn't exist on the system, a typical sign of password spraying or guessing.

## Response
- Block the source IP. Wazuh Active Response can do this automatically on rule 5712.
- Harden SSH: key-only authentication (`PasswordAuthentication no`), disable root login, and consider fail2ban.
