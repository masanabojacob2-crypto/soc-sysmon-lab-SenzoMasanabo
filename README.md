# SOC Sysmon Lab - Senzo Masanabo

## What I Did
I built a Windows lab from scratch and simulated a full attack, then detected it:
1. Ran recon commands (whoami, hostname, ipconfig)
2. Dropped a malicious .ps1 file in %TEMP%
3. Made a DNS lookup to example.com
4. Made a C2 connection on Port 443
5. Added persistence via Registry Run Key

I used Sysmon to capture every step with Event IDs 1, 11, 22, 3, and 13.

## Why I Did It
I wanted to practice in a real lab so I could:
- Learn how a real attack looks in logs, not just in theory
- Learn how to separate real alerts from noise
- Learn how to map detections to MITRE ATT&CK

## How I Resolved The Problem / What I Learned

**Problem 1: Too much noise in logs**
At first, Sysmon showed hundreds of normal Windows events. I couldn't see the attack.
**How I fixed it:** I filtered by Event ID and by my test file name (test.ps1) and my test domain (example.com). This taught me how analysts triage.

**Problem 2: I didn't understand Persistence**
I saw Event ID 13 but didn't know why it mattered.
**How I fixed it:** I researched MITRE T1060 - Registry Run Keys. I learned the attacker uses this so the malware runs again after reboot. Now I check Run Keys first in any investigation.

**Problem 3: I broke my own lab**
I changed a Sysmon config setting and logs stopped coming through.
**How I fixed it:** I checked the Sysmon service, re-applied the config, and tested again. This is what Wendy calls "Break it and fix it" - that's how I actually learned how Sysmon works.

## What I Detected

| Attack Step | Event ID | What I Saw | MITRE |
| :--- | :--- | :--- | :--- |
| Recon | 1 | whoami, hostname, ipconfig | T1059 |
| File Drop | 11 | test.ps1 created in %TEMP% | T1105 |
| DNS Lookup | 22 | Query for example.com | T1071 |
| C2 Connection | 3 | Outbound to Port 443 | T1071 |
| Persistence | 13 | Registry Run Key added | T1060 |

## Evidence
Screenshots of each Event ID are in this repo.

## In My Own Words
A SOC analyst doesn't just look for "bad" - they look for a story. Recon + File Drop + DNS + C2 + Persistence together = one attack chain. One event alone might be normal. Together, they are an incident.
