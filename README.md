<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/warden-logo-dark.svg">
  <img src="images/warden-logo-light.svg" alt="WARDEN" width="360">
</picture>

**W**azuh **A**lert **R**esponse & **D**etection **EN**gine

Detects SSH attacks in real time, blocks the attacker on the host **and** on the firewall,
and explains every decision to the analyst.

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.14-00A9E0)
![FortiGate](https://img.shields.io/badge/Firewall-FortiGate%207.4-EE3124)
![n8n](https://img.shields.io/badge/SOAR-n8n-EA4B71)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/automated%20tests-116-2BB673)

<img src="images/demo.gif" alt="WARDEN blocks an SSH brute force on the host and the FortiGate" width="100%"/>

**[Watch the full demo (76 s)](video/WARDEN_demo.mp4)**

</div>

> This repository presents the project: how it works and what it did in the lab.
> The source code is private. For a live demo or a technical discussion, contact me on LinkedIn.

---

## The problem

A SIEM raises alerts one by one: *failed login*, *failed login*, *login succeeded*, *new user added*.
Each one looks routine. Together, they describe an intrusion.

WARDEN sits behind Wazuh, groups the alerts into one incident per attacker, follows that attacker
along the kill chain, and stops them.

<img src="images/architecture.png" alt="WARDEN architecture" width="100%"/>

## Results measured in the lab

Every figure comes from real attacks launched from Kali against a VirtualBox lab.

| Test | Result |
|---|---|
| SSH brute force, filmed in the demo | Blocked on the host and the FortiGate **310 ms** after detection |
| First attack through the FortiGate | Blocked at both points in **1.8 s** |
| Second attack from the same address | Blocked in **160 ms**, for 6 hours instead of 1 |
| Failed logins from an allowlisted admin PC | Reported, **not blocked** |
| Login on a decoy account | Flagged on the first attempt |
| Login name written to fool the AI analyst | Detected and withheld from the AI (MITRE ATLAS AML.T0051) |
| Self-test of the whole detection chain | Test event back through Wazuh in **1.11 s** |

<img src="images/blocked_310ms.png" alt="Dashboard: attacker blocked in 310 ms" width="100%"/>

## What makes it different

**It explains itself.** Each block comes with its reasons, confidence, duration and a way to undo it.
The analyst can lift the block on the host and the firewall with one button.

<img src="images/decision_explained.png" alt="Incident contained at stage 2 of 5, with the reasons for the block" width="100%"/>

**It protects its own AI.** An attacker controls part of the logs, such as the login name, and can use
it to talk to an AI assistant. WARDEN detects such text, keeps it away from the AI, and treats the
attempt as evidence. The AI only writes the summary; it never decides what to block.

<img src="images/ai_manipulation_caught.png" alt="Decoy account and AI manipulation attempt, both detected" width="100%"/>

**It blocks in two independent places.** If the host block fails, the firewall still holds.

<img src="images/fortigate_deny.png" alt="FortiGate log: traffic from the attacker denied by policy WARDEN_DENY" width="100%"/>

**It tests itself.** Every 15 minutes it sends a harmless test event through the whole chain, to prove
that a real attack would still be detected.

## Detection coverage

| Kill-chain stage | MITRE ATT&CK |
|---|---|
| Reconnaissance | T1595 Active Scanning |
| Credential access | T1110 Brute Force |
| Initial access | T1078 Valid Accounts |
| Privilege escalation | T1548.003 Sudo |
| Persistence | T1136.001 Create Account, T1098 Account Manipulation |

## After the block

High and critical incidents go to an n8n workflow: VirusTotal and MISP lookups, a Gemini summary,
a TheHive alert ready to become a case, and an e-mail to the analyst.

<img src="images/n8n_execution.png" alt="n8n execution for a high severity incident" width="100%"/>

## Current limits

WARDEN is a working prototype, validated in an isolated lab, not in production. It covers SSH attacks
on Linux. Next steps: Windows and web attack sources, an audit log of analyst actions, several analyst
roles with MFA, and load testing.

## Author

**Sidimohamed Aida**, 5th-year Cybersecurity Engineering student, EPI Digital School, Sousse (Tunisia).

Designed, developed, deployed, and validated by me in my own cybersecurity lab, with AI-assisted development.

© 2026 Sidimohamed Aida. All rights reserved. See [LICENSE](LICENSE).
