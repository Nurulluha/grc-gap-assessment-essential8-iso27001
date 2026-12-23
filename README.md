# Cyber Security Gap Assessment & Mini Risk Register: LuhaLedger Accounting Pty Ltd

**Author:** Nurul Luha  
**GitHub:** [github.com/Nurulluha](https://github.com/Nurulluha) | **LinkedIn:** [linkedin.com/in/nurulluha11](https://www.linkedin.com/in/nurulluha11)  
**Date:** December 2026  
**Frameworks:** Australia’s Essential Eight Maturity Model (Nov 2023) & ISO/IEC 27001:2022 Annex A  
**Assessment Target:** Essential Eight Maturity Level 1 (ML1) baseline + foundational ISO 27001:2022 readiness  
**PDF Report:** [View / Download the 2-Page PDF Report](./docs/luhaledger_grc_gap_assessment.pdf)

> **Disclaimer:** *LuhaLedger Accounting Pty Ltd is a fictional organization created solely for educational and cybersecurity portfolio demonstration purposes. © 2026 Nurul Luha.*

---

## Executive Summary

This project delivers a structured **Governance, Risk & Compliance (GRC)** baseline assessment for a fictional 22-person accounting firm operating across Melbourne (Australia) and Colombo (Sri Lanka). It evaluates current posture across all eight mitigation strategies of Australia’s **Essential Eight Maturity Model**, maps every gap to **ISO/IEC 27001:2022 Annex A** controls, scores nine operational risks, and proposes a practical **90-day prioritized remediation roadmap**.

* **Overall Current Posture:** Essential Eight **Maturity Level 0 (ML0)** *(7 strategies Not Met; 1 Partially Met)*
* **Top Immediate Priorities (Days 1–14):** Enforce MFA across 100% of accounts, remove local/shared admin privileges, and block public access on the archived AWS S3 bucket.
* **Key Insight:** Most early-stage risk reduction requires **configuration changes using existing licenses**, not expensive new security tools.

---

## 1. Organization Profile & Assessment Scope

**LuhaLedger Accounting Pty Ltd** is a fictional boutique bookkeeping and tax advisory firm serving small businesses, with **16 staff in Melbourne (Australia)** and a **6-person remote delivery team in Colombo (Sri Lanka)**. The firm handles sensitive PII, tax file records, payroll files, and bank statements.

* **In-Scope Systems:** Microsoft 365 Business (Exchange Online, SharePoint, OneDrive, Teams), a cloud accounting SaaS platform, 22 Windows 11 laptops, and 1 AWS S3 bucket storing archived PDF client reports.
* **IT Support Model:** No dedicated internal IT/security team; managed day-to-day by the Office Manager alongside a part-time outsourced Managed Service Provider (MSP).
* **Assumptions:** Evidence is based on simulated stakeholder interviews and configuration snapshots (no live penetration test or formal certification audit was conducted).

---

## 2. Framework & Risk Scoring Methodology

* **Essential Eight Maturity Levels (ML0–ML3):** Rated from *ML0* (weaknesses in overall posture that opportunistic attackers could exploit) through *ML3* (stronger resilience against adaptive tradecraft). Target is **ML1** (protection against widely available, commodity tradecraft) across all eight strategies before advancing to **ML2** (such as phishing-resistant MFA and centralised logging).
* **2026 Framework Context (ASD Essentials):** On 15 October 2026, the Australian Signals Directorate (ASD) published **ASD Essentials**, a broader, principles-based evolution of the Essential Eight across three chapters (*enterprise IT, operational technology, and cloud*). Both frameworks remain live on `cyber.gov.au` while transition continues into 2027, and existing Essential Eight work carries forward—so this baseline uses the Essential Eight Maturity Model (Nov 2023) while retaining evidence ready for future mapping.
* **Risk Score Formula:** `Inherent Risk Score = Likelihood (1–5) × Impact (1–5)`
  * **Critical:** 20–25 | **High:** 12–19 | **Medium:** 6–11 | **Low:** 1–5

---

## 3. Control Gap Assessment (Essential Eight → ISO/IEC 27001:2022 Annex A)

| # | Essential Eight Strategy | Key ISO/IEC 27001:2022 Annex A Controls | Observed Current State | Maturity / Gap Status | Target State (90 Days / ML1 Baseline) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Multi-factor authentication (MFA)** | `A.5.17` Authentication information; `A.8.5` Secure authentication | MFA enabled optionally for 8 of 22 staff; disabled for 6 remote Colombo accounts, shared `admin@` inbox, and AWS IAM users. | **Not Met (ML0)** | Enforce MFA for 100% of M365, accounting SaaS, and AWS users; eliminate shared logins. *(Plan phishing-resistant MFA for ML2.)* |
| **2** | **Restrict administrative privileges** | `A.5.15` Access control; `A.5.18` Access rights; `A.8.2` Privileged access rights | All finance staff have local admin on laptops; 5 users hold Global Admin in M365; no separate admin accounts for email/browsing. | **Not Met (ML0)** | Remove local admin rights from standard users; restrict Global Admin to 2 dedicated admin accounts; review access regularly. |
| **3** | **Regular backups** | `A.5.29` Information security during disruption; `A.5.30` ICT readiness for business continuity; `A.8.13` Information backup | Team relies on OneDrive sync as "backup." AWS S3 versioning is off. No offline/immutable backup and zero restore tests performed. | **Not Met (ML0)** | Deploy automated daily encrypted backups for M365 & S3 with immutability (Object Lock / WORM) and execute documented restore tests. |
| **4** | **Patch applications** | `A.8.8` Management of technical vulnerabilities; `A.8.19` Installation of software on operational systems | Browsers and PDF readers rely on manual user updates; no automated asset discovery or regular vulnerability scanning. | **Not Met (ML0)** | Automate updates via Intune/MSP with fortnightly asset discovery and scanning; patch online services within 48h (if critical/exploited) or 2 weeks otherwise, and Office/browsers/PDF tools within 2 weeks. |
| **5** | **Patch operating systems** | `A.8.8` Management of technical vulnerabilities; `A.8.9` Configuration management | Windows Update deferred indefinitely on 7 laptops; 2 legacy devices run outdated builds with no asset inventory check. | **Partially Met** | Enforce Windows 11 workstation patching within 1 month (48h for critical/exploited internet-facing OS); replace unsupported operating systems. |
| **6** | **Restrict Microsoft Office macros** | `A.8.7` Protection against malware; `A.8.1` User endpoint devices | Macros enabled by default across all 22 laptops so staff can open client Excel workbooks without prompts. | **Not Met (ML0)** | Block macros from the internet; disable macros for users without a business need; restrict approved macros to signed/trusted locations. |
| **7** | **User application hardening** | `A.8.9` Configuration management; `A.8.23` Web filtering | No browser hardening policy; staff freely install browser extensions and view web ads on research sites. | **Not Met (ML0)** | Block web ads and unapproved browser extensions via managed browser policies (Edge/Chrome) and lock user-editable security settings. |
| **8** | **Application control** | `A.8.7` Protection against malware; `A.8.19` Installation of software on operational systems | No allow-listing; users can run arbitrary `.exe` files, scripts, and installers from `Downloads` and `%TEMP%` folders. | **Not Met (ML0)** | Pilot Windows Defender Application Control (WDAC) / AppLocker in audit mode, then block unapproved executables/scripts in user and temp folders. |
| **+1** | *Cross-cutting Governance & Cloud Readiness* | `A.5.9` Inventory of information and other associated assets; `A.5.16` Identity management; `A.5.23` Information security for use of cloud services; `A.5.24` Incident management planning and preparation; `A.5.34` Privacy and protection of PII; `A.6.3` Awareness, education and training; `A.6.8` Event reporting; `A.8.15` Logging; `A.8.16` Monitoring activities; `A.8.24` Use of cryptography | No formal asset register, AWS bucket review, centralised log retention, incident response playbook, or staff phishing training. | **Major Gap** | Build asset/SaaS inventory, enforce AWS S3/IAM least privilege & encryption, enable unified M365/AWS audit logging, draft 1-page IR playbook, and run staff phishing training. |

---

## 4. Mini Risk Register

| Risk ID | Risk Scenario & Business Impact | Mapped Controls | L | I | Inherent Score | Risk Rating | Risk Owner | Target Residual Score |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **R-01** | **Account takeover via phishing / credential stuffing:** Stolen password compromises M365 email, payroll records, or AWS storage (no MFA). | E8: MFA · `A.5.17`, `A.8.5` | 5 | 5 | **25** | **Critical** | Office Mgr / MSP | 5 *(1×5)* |
| **R-02** | **Unrestricted privilege escalation / insider error:** Compromised laptop with local or Global Admin rights leads to tenant-wide takeover. | E8: Admin Privs · `A.5.15`, `A.5.18`, `A.8.2` | 4 | 5 | **20** | **Critical** | MSP Lead | 4 *(1×4)* |
| **R-03** | **Ransomware or accidental wipe with no recovery:** OneDrive sync replicates encrypted/deleted files; missing backups cause multi-day outage and client loss. | E8: Backups · `A.5.29`, `A.5.30`, `A.8.13` | 4 | 5 | **20** | **Critical** | Managing Partner | 5 *(1×5)* |
| **R-04** | **Exploitation of unpatched apps / OS:** Outdated PDF reader, browser, or Windows build exploited via malicious attachment or drive-by link. | E8: Patch Apps/OS · `A.8.8`, `A.8.9` | 4 | 4 | **16** | **High** | MSP Lead | 4 *(1×4)* |
| **R-05** | **Malware delivery via malicious Excel macro:** Bookkeeper opens poisoned invoice/tax spreadsheet, triggering payload execution. | E8: Macros · `A.8.7`, `A.8.1` | 4 | 4 | **16** | **High** | Finance Lead | 4 *(1×4)* |
| **R-06** | **Delayed breach detection & blind forensics:** Absence of centralised logs prevents spotting impossible-travel logins or bulk downloads (also blocks ML2). | `A.8.15`, `A.8.16` | 3 | 4 | **12** | **High** | MSP Lead | 4 *(1×4)* |
| **R-07** | **Exposed client records via cloud misconfiguration:** Public/overly permissive S3 bucket or stale ex-contractor account exposes Australian client PII. | `A.5.9`, `A.5.16`, `A.5.23`, `A.5.34`, `A.8.24` | 3 | 4 | **12** | **High** | MSP Lead | 4 *(1×4)* |
| **R-08** | **Uncontrolled incident response & human error:** Staff do not recognize phishing lures or know whom to alert within the first hour of a suspected breach. | `A.5.24`, `A.6.3`, `A.6.8` | 3 | 4 | **12** | **High** | Office Mgr | 4 *(1×4)* |
| **R-09** | **Malicious browser extension or unapproved software:** Users run portable tools or rogue extensions that steal session cookies from cloud accounting portals. | E8: App Control, Hardening · `A.8.19`, `A.8.23` | 3 | 3 | **9** | **Medium** | MSP Lead | 3 *(1×3)* |

---

## 5. Prioritized Fix Table (90-Day Remediation Roadmap)

| Priority | Phase | Remediation Action | Linked Risk(s) | Effort / Cost* | Target Owner | Verification Evidence / KPI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P1** | **Days 1–14** *(Quick Wins)* | Enforce MFA across 100% of M365, accounting SaaS, and AWS accounts; remove shared `admin@` password login; enable S3 Block Public Access + bucket encryption. | R-01, R-07 | Low / $0 | MSP Lead | Conditional Access / IAM MFA report shows 100% enrolled; AWS S3 public access check = Blocked. |
| **P2** | **Days 1–14** *(Quick Wins)* | Revoke local admin rights on 22 laptops; limit M365 Global Admin to 2 dedicated admin accounts; offboard stale ex-staff accounts. | R-02, R-07 | Low / $0 | MSP Lead | Screenshot of role assignments + signed offboarding checklist. |
| **P3** | **Days 15–30** | Block Microsoft Office macros from the internet and disable macros for non-essential users (signed/trusted exception list for tax team). | R-05 | Low / $0 | Finance Lead & MSP | GPO/Intune policy export confirming internet macros blocked. |
| **P4** | **Days 15–30** | Deploy automated M365 cloud-to-cloud backup + AWS S3 Versioning/Object Lock (WORM), then execute a documented test restore of 1 mailbox + 5 PDF files. | R-03 | Medium / Low monthly SaaS | Managing Partner & MSP | Dated restore test log showing time-to-recover (RTO) & zero corruption. |
| **P5** | **Days 31–60** | Enable automated patch management + fortnightly asset discovery/scanning aligned to E8 ML1 timeframes (48h critical online / 2w apps / 1m workstations). | R-04 | Medium / MSP bundle | MSP Lead | Monthly patch compliance report ≥ 95% on time. |
| **P6** | **Days 31–60** | Enable unified M365 audit logging + AWS CloudTrail retention routed to a central log view with alerts for failed logins and mass downloads. | R-06 | Medium / Low–Mod | MSP Lead | Active alert rule export + sample test alert email. |
| **P7** | **Days 31–60** | Publish a 1-page Incident Response Playbook (with Melbourne/Colombo escalation contacts & breach reporting triggers) and run a 45-minute staff phishing workshop. | R-08 | Low / Internal time | Office Mgr | Signed IR playbook + attendance log (100% completion). |
| **P8** | **Days 61–90** | Apply managed browser hardening policies (block web ads/unapproved extensions) and build a complete hardware/SaaS asset inventory (`A.5.9`). | R-07, R-09 | Low / $0 | Office Mgr & MSP | Managed browser policy JSON + maintained asset CSV. |
| **P9** | **Days 61–90** | Pilot Windows application control (WDAC/AppLocker) in audit mode on 3 laptops, tune approved tools, then enforce blocking of untrusted scripts/executables in user/temp folders. | R-09 | High / Internal + MSP | MSP Lead | Audit-mode review sign-off + enforcement status report. |

*\*Effort/cost estimates assume existing Microsoft 365 Business licenses and standard MSP support hours.*

---

## 6. Self-Review: What I Would Change / Improve Next

If I expanded this into a live client engagement, I would make three improvements:

1. **Quantify business & regulatory impact:** Estimate hourly/daily downtime cost and explicitly map breach-notification duties (such as Australia's Notifiable Data Breaches scheme and Sri Lanka's Personal Data Protection Act for cross-border processing).
2. **Add an evidence & exception register:** Track policy exports, dated screenshots, and time-bound risk exceptions so controls remain continuously auditable instead of a point-in-time snapshot.
3. **Dual-tag controls to ASD Essentials:** Once ASD finalizes transition timelines into 2027, map every action directly to the relevant *ASD Essentials* enterprise IT and cloud chapters so leadership does not lose visibility during the move away from maturity levels.

---

## References

* Australian Signals Directorate (ASD) — [Essential Eight Maturity Model](https://www.cyber.gov.au/publication/essential-eight-maturity-model) *(November 2023)*
* Australian Signals Directorate (ASD) — [Essential Eight Overview](https://www.cyber.gov.au/essential-eight)
* ISO/IEC 27001:2022 Annex A Control Structure *(93 controls across A.5 Organizational, A.6 People, A.7 Physical, and A.8 Technological themes)*

---

**Author:** Nurul Luha · Colombo, Sri Lanka  
[GitHub](https://github.com/Nurulluha) · [LinkedIn](https://www.linkedin.com/in/nurulluha11)
