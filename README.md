# SOC Sysmon Lab - Senzo Masanabo
Built a Windows Sysmon lab to simulate attacker behaviour and detect it.

## What I Detected

| Event ID | Attack Simulated | Detection |
| :--- | :--- | :--- |
| 1 & 5 | Recon - whoami, hostname, ipconfig | Process Create + Process Terminated |
| 11 | File Drop - .ps1 in %TEMP% | FileCreate - .txt correctly ignored as noise |
| 22 | DNS Lookup - example.com | DNS query captured before connection |
| 3 | C2 - Network Connection to 443 | Network connection, Initiated: true |
| 13 | Persistence - Registry Run Key | Registry SetValue, MITRE T1060 |

## Evidence

![Sysmon Running](01-Sysmon-Running-Proof.png)
![Recon](03b-Recon-Enumeration-Commands.png)
![Full Lifecycle](03d-Event-ID-1-and-5-whoami-Full-Lifecycle.png)
![File Create](04-Event-ID-11-FileCreate-PS1-in-TEMP.png)
![DNS](05-Event-ID-22-DNS-Query-example.com.png)
![Network](06-Event-ID-3-Network-Connection.png)
![Persistence](07-Event-ID-13-Registry-Persistence-T1060.png)

## Key Skills Learned
- Sysmon installation & config tuning
- MITRE ATT&CK mapping (T1060, T1059)
- Filtering noise vs. true positives
- Full attack lifecycle: Recon -> Drop -> C2 -> Persistence
