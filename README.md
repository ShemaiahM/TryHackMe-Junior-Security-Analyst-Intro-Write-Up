# TryHackMe-Junior-Security-Analyst-Intro-Write-Up
TryHackMe room Junior Security Analyst Intro/Malicious IP investigation.

# TryHackMe Room: Junior Security Analyst Intro
> *Malicious IP Investigation Write-up & Notes*

---

## Objective
Inspect the SIEM Dashboard to find and investigate a malicious IP address from the Critical Alerts.

## Tools Used
* TryHackMe
* Browser
* TryHackMe SIEM

---

## Indicators Found
* **Unauthorized Login Attempts:** Detected from IP address `221.181.185.159` to port 22 on June 16th, 2026 at 10:58.
* **Successful SSH Login:** Detected from the suspicious IP address `221.181.185.159` on June 16th, 2026 at 11:02.

---<img width="952" height="946" alt="siem dashborad" src="https://github.com/user-attachments/assets/9fcb4ad2-df91-454d-beac-5d1d369e4953" />


## Actions Taken
1. Used **IP Hunter** to check the IP address.
2. Found that the IP address identification is classified as malicious. `221.181.185.159` was found in our database as malicious and involved in 4 cyber attacks.
3. *Sidenote:* Websites used to confirm malicious IPs are **AbuseIPDB** and **Cisco Talos Intelligence**.

<img width="900" height="775" alt="ipaddress" src="https://github.com/user-attachments/assets/586e0bb8-e6c0-4b7c-9e2a-ef20dedde7bf" />
<img width="922" height="952" alt="iphunter" src="https://github.com/user-attachments/assets/15c9dae4-43d2-4f2b-b469-c4605d161c68" />



## Escalation & Mitigation
Further escalation is needed. This may be a small incident event; regardless, it is a threat and a risk, and therefore needs to be escalated to the correct team lead. This case would be escalated to **Will Griffin, SOC Team Lead**.

I will now block the malicious IP address on the firewall to stop or slow down the attack, while the SOC Team Lead will further investigate the attack in more detail.

<img width="922" height="966" alt="escalation" src="https://github.com/user-attachments/assets/63cdfdf3-8fed-4878-abbd-d81049fa2a5e" />

<img width="916" height="950" alt="firewall block list" src="https://github.com/user-attachments/assets/e3318f61-2d96-47c3-a121-c34d71d51381" />


## What Was Learnt?
* How to use an IP address checker & knowledge of what sites to use to confirm malicious IPs (i.e., AbuseIPDB and Cisco Talos Intelligence).
* The importance of verifying domains.
* How to report an incident to the correct person (The SOC Team Lead).
* Implementation of using the firewall to block an IP address.
