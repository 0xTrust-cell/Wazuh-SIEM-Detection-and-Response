# Wazuh Detection and Response Home Lab

I monitored an Ubuntu endpoint with Wazuh, attacked it in a virtual lab, closed detection gaps with custom rules and automated the blocking of an SSH brute-force attack.

**Date:** December 23, 2026 (times are US Central)

## Results

| Test | ATT&CK | First result | Final result |
|---|---|---|---|
| File tampering | T1565.001 | Detected, level 7 (rule 550) | Same |
| Port scan | T1046 | No alert found | Level 10 (custom rule 100101) |
| SSH brute force | T1110 | Detected, level 10 (rule 5763) | Source IP automatically blocked |
| New local user | T1136.001 | Detected, level 8 (rule 5902) | Same |
| Cron persistence | T1053.003 | Level 3 only (rule 80790) | Level 10 (custom rule 100102) |

## Lab setup

| Machine | Role | IP |
|---|---|---|
| Ubuntu Server | Wazuh 4.14 manager, indexer, dashboard | 192.168.12.135 |
| Ubuntu Desktop 24.04.5 | Monitored agent (target) | 192.168.12.136 |
| Kali Linux | Attacker | 192.168.12.137 |

```mermaid
flowchart LR
    K[Kali attacker .137] -->|Nmap and Hydra| D[Ubuntu agent .136]
    D -->|Logs and events| S[Wazuh server .135]
    S -->|Active response| D
```

![Wazuh overview](screenshots/01-overview.png)

## 1. Baseline

### Configuration assessment (CIS Ubuntu 24.04 v1.0.0)

110 passed, 116 failed, 53 not applicable, score 48%.

![CIS baseline](screenshots/02-cis-baseline.png)

### Vulnerability detection

780 findings: 50 critical, 255 high, 264 medium, 32 low, 179 pending evaluation. They came from two packages: the Linux kernel image (632) and Firefox (148). These counts are unverified scanner output. Patching and rescanning are not part of this report.

![Vulnerability baseline](screenshots/03-vuln-baseline.png)

### Alert triage

![Alerts at baseline](screenshots/04-alerts-baseline.png)
![Alerts including two failed logins](screenshots/05-alerts-triage.png)
![Failed login events](screenshots/06-failed-logins.png)

| Time | Rule | Verdict | Reason |
|---|---|---|---|
| 16:22 | 5503 | Benign true positive | Failed login by the lab owner |
| 16:26 | 2501 | Benign true positive | Failed login by the lab owner |

## 2. Hardening

- Installed and enabled `auditd`
- Installed SSH as the test target, with root login and X11 forwarding disabled, 4 authentication tries and a 60 second login grace time
- Enabled the UFW firewall with logging, allowing only SSH

**Accepted risk:** password login stayed enabled so that brute force could be tested.

After these changes: 130 passed, 140 failed, 9 not applicable, score still 48%. The new services made 44 previously skipped checks applicable, so passes rose by 20 and failures by 24.

![CIS after changes](screenshots/07-cis-after.png)

## 3. Visibility

Added [audit rules](wazuh/50-lab.rules) for account, sudo and cron files, then configured the [agent](wazuh/agent_ossec_additions.xml) to collect audit logs and monitor `/opt/labdata` in real time.

![Audit test](screenshots/08-audit-test.png)

Appending text to a mock payroll file raised rule 550.

![File integrity alert](screenshots/09-fim-alert.png)

## 4. Attacks, detection and response

### Port scan

```bash
sudo nmap -sS -p 1-1000 192.168.12.136
sudo nmap -sV -p 22 192.168.12.136
```

Only port 22 was open. UFW logged blocked connections, but searching Wazuh for the attacker's IP returned nothing. (The Kali clock was set to UTC-5, so it reads one hour ahead.)

![Nmap results](screenshots/10-nmap.png)
![UFW log](screenshots/11-ufw-log.png)
![No Wazuh results](screenshots/12-scan-missed.png)

**Root cause:** `wazuh-logtest` showed that the source IP and ports were not being extracted from the UFW line.

![Log test before](screenshots/13-logtest-before.png)

**Fix:** added ufw.log to the agent's log collection, wrote a [decoder](wazuh/ufw_decoders.xml) and two [rules](wazuh/ufw_rules.xml). Rule 100101 fires on repeated blocks from one source within 60 seconds.

The dashboard rejected a file name with an extra dot, so I renamed it with an underscore.

![File name error](screenshots/14-filename-error.png)
![Log test after](screenshots/15-logtest-after.png)
![Port scan detected](screenshots/16-scan-detected.png)

### SSH brute force

```bash
for i in $(seq 1 20); do echo "wrongpass$i"; done > pass.txt
hydra -l sysadmin -P pass.txt -t 4 ssh://192.168.12.136
```

Built-in rule 5763 fired at 17:16:44.

![Brute force detection](screenshots/17-bruteforce.png)

**Response:** configured [Active Response](wazuh/manager_active_response.xml) to run `firewall-drop` for 180 seconds on rule 5763.

**Troubleshooting:** the first attempt did not block. The agent's response log showed the script never ran, and the block was missing from the manager configuration.

![Response not running](screenshots/18-response-not-running.png)

After adding it and restarting the manager, the block was logged (rule 651) under 2 seconds after the brute-force alert.

![Host blocked](screenshots/19-host-blocked.png)

### Persistence

Simulated on the endpoint itself, as an intruder might act after gaining access.

```bash
sudo useradd -m labintruder
sudo usermod -aG sudo labintruder
echo '*/5 * * * * root /bin/true' | sudo tee /etc/cron.d/labpersist
```

The new user raised level 8 alerts, but the cron file rated only level 3.

![Persistence alerts](screenshots/20-persistence.png)

**Fix:** custom [rule 100102](wazuh/persistence_rules.xml). I recreated the cron file to confirm it.

![Cron rule](screenshots/21-cron-rule.png)

## Limitations

- The port scan rule only sees connections that UFW blocks and logs, and slow scans can stay under its threshold.
- The cron rule covers new files in `/etc/cron.d`, not edits to existing files or user crontabs.
- I did not identify a specific alert for adding the user to the `sudo` group.
- The block is temporary and does not replace key-based SSH authentication.

## Next steps

- Patch and rescan, verifying the Firefox and kernel findings
- Work through the remaining CIS failures
- Alert on `sudo` group changes
- Switch SSH to key-based login
