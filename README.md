# Vastra – SOC Monitoring & Incident Response Lab

A home lab where I deployed Wazuh SIEM, onboarded a Windows 11 endpoint with Sysmon, simulated local account attacks and investigated the results.

## Architecture

```
Windows 11 laptop (Sysmon + Wazuh agent)
                  |
                  |  events
                  v                                                                                                     Ubuntu Server VM (Wazuh 5.0 SIEM)
                  |
                  v                                                                                                  Dashboard (Threat Hunting)                                                                                                 ```

## Tools

- Wazuh 5.0 (all-in-one) on Ubuntu Server
- Sysmon with the SwiftOnSecurity configuration
- Windows Security event logs and PowerShell
- VMware

## Setup

1. Created an Ubuntu Server VM and installed Wazuh.
2. Enrolled the Windows 11 endpoint using an enrollment token.
3. Installed Sysmon:

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

4. Added the Sysmon channel to the agent's `ossec.conf` and restarted the agent:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Attack simulation

Run only on a system you own. The test account was deleted afterwards.

```powershell
net user soctest "<temporary-password>" /add
1..10 | ForEach-Object { net use \\127.0.0.1\IPC$ /user:soctest wrongpass }
net localgroup administrators soctest /add
$c = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes('whoami'))
powershell.exe -enc $c
net user soctest /delete
```

## Findings

| Time (IST) | Activity | Source |
| --- | --- | --- |
| 10:59:07 | Account `soctest` created | Wazuh |
| 10:59:17 | Logon failure | Wazuh |
| 10:59:58 | Added to privileged group | Wazuh |
| 11:00:14 | Encoded PowerShell started `whoami.exe` | Sysmon (local log) |
| 11:00:38 | Test account removed | Wazuh |

MITRE ATT&CK: T1136.001, T1110, T1098, T1059.001

Vulnerability Detection also reported 7 Critical and 5 High findings on the endpoint, separate from the simulation.

## Detection gap

Sysmon recorded the encoded PowerShell command, but no Critical or High finding flagged it. Lower levels were only partly reviewed.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Enrollment rejected: invalid client authentication | Generated a new token and reinstalled the agent |
| Sysmon channel not collected | Added it to `ossec.conf` |

## Next steps

- Write a detection for encoded PowerShell
- Patch the vulnerable software
- Set an account lockout policy

## Incident report

[Read the incident report](Vastra-SOC-Incident-Report.pdf)

## Screenshots

### Active agent
![Active agent](screenshots/01-active-agent.png)

### Attack timeline
![Attack timeline](screenshots/02-attack-timeline.png)

### Failed logon (Event 4625)
![Failed logon](screenshots/03-failed-logon-4625.png)

### Encoded PowerShell in Sysmon
![Encoded PowerShell](screenshots/04-sysmon-encoded-powershell.png)

### Vulnerability findings
![Vulnerabilities](screenshots/05-vulnerabilities.png)

### Configuration assessment
![Configuration assessment](screenshots/06-configuration-assessment.png)
