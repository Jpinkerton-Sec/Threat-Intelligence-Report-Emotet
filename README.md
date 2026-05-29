# Threat Intelligence Report — Emotet

**Author:** Jacob Pinkerton | **Date:** May 2026 | **Framework:** MITRE ATT&CK

---

## 1. Executive Summary

*Write this last. 3-5 sentences written for a non-technical audience. Cover what Emotet is, why it matters, and what the key risk is.*

---

## 2. Malware Overview

- **Type:** MALWARE
- **First observed:** June 2014, as a banking trojan, often referred to as Geodo or Feodo
- **Current status:** Active. Emotet was taken down by a coordinated international law enforcement operation in January 2021, however this malware has had a resurgence from then, coming back in Novemeber 2021, it is still an active threat since. As recently as May 2026, new Emotet samples continue to appear in malware analysis platforms, predominantly delivered via malicious Word documents with macros, consistent with it's established delivery methods.
- **Primary targets:** Businesses, Government organisations, and critical infrastructure sectors globally, the original targets were banking and financial institutions at its origins, but it has since evoled to an indiscriminate threat. healthcarem finance and tech are all at risk and rfrequently targeted due to the value of stolen data. Windows based systems are the primary platform.
- **Notable campaigns:** There are many notable campaigns that can be traced back to Emotet, just one to name would be the **Healthcare Sector, USA (2023)**, ["Emotet campaigns delivered payloards to healthcare providers, compromising sensitive systems and prompting alerts from U.S authorities"](https://www.radware.com/cyberpedia/bot-management/emotet-anatomy-examples-and-defense/#EmotetHistory)

---

## 3. Tactics, Techniques & Procedures (TTPs)

| Tactic | Technique | ATT&CK ID | Notes |
|---|---|---|---|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | Malicious Word docs with macros |
| Execution | User Execution | T1204 | User must open attachment |
| Persistence | Registry Run Keys / Startup Folder | T1547.001 | |
| Defense Evasion | Obfuscated Files or Information: Binary Padding | T1027.001 | Inflates malicious files and malware |
| Credential Access | Credentials from Password Stores/Web Browsers | T1555.003 | Browser password grabber modules |
| Discovery | Account Discovery: Email Account | T1087.003 | Leverages a modules that can scrape E-mail addresses from Outlook |
| Lateral Movement | Exploitation of Remote Services | T1210 | Exploits SMB vulnerability exploit, like "EternalBlue" |
| Command & Control | Encrypted Channel | T1573 | Has encrypted data before sending to the C2 server |
| Impact | Resource Hijacking | T1496 | Emotet-compromised machines are rented to other threat groups as a botnet, consuming system resources and enabling further criminal operations |

_Note: Emotet rarely constitutes the final impact itself. It functions primarily as a dropper and access broker, meaning the ultimate damage is typically delivered by secondary payloads. Ransomware families including Ryuk, Conti, and TrickBot have all been distributed via Emotet-compromised infrastructure, making the downstream business impact significantly greater than Emotet alone would suggest._

---

## 4. Indicators of Compromise (IOCs)

| Type | Value | Notes |
|---|---|---|
| File hash (MD5) | | |
| File hash (SHA256) | | |
| Known C2 IP | | |
| Malicious domain | | |
| File name | | |

*Source IOCs from MalwareBazaar (bazaar.abuse.ch) or any.run — search Emotet*

---

## 5. Attack Lifecycle

*Write a short paragraph or numbered steps walking through how an Emotet infection typically unfolds, from the phishing email landing in an inbox through to payload delivery. Plain English, one sentence per stage is fine.*

1.
2.
3.
4.
5.

---

## 6. Defensive Recommendations

*List practical mitigations. Tie each one back to a MITRE ATT&CK mitigation ID where possible.*

- Disable Office macros by default (mitigates T1566.001)
- Email filtering and attachment sandboxing
- Block known malicious IPs and domains at the firewall
- Endpoint detection with behavioural monitoring
- User awareness training on phishing

---

## 7. Conclusion

*2-3 sentences summarising the threat, the risk it poses, and the most important defensive action.*

---

## 8. References

- [MITRE ATT&CK — Emotet (S0367)](https://attack.mitre.org/software/S0367)
- [MalwareBazaar — Emotet](https://bazaar.abuse.ch/browse/tag/Emotet/)
- *Add any additional sources here*# Threat-Intelligence-Report-Emotet
Author: Jacob Pinkerton | Date: May 2026 | Framework: MITRE ATT&amp;CK
