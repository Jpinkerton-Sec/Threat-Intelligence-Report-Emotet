# Threat Intelligence Report — Emotet

**Author:** Jacob Pinkerton | **Date:** May 2026 | **Framework:** MITRE ATT&CK

---

## 1. Executive Summary

*Write this last. 3-5 sentences written for a non-technical audience. Cover what Emotet is, why it matters, and what the key risk is.*

---

## 2. Malware Overview

- **Type:** MALWARE
- **First observed:** June 2014, as a banking trojen, often referred to as Geodo or Feodo
- **Current status:** Active. Emotet was taken down by a coordinated international law enforcement operation in January 2021, however this malware has had a resurgence from then, coming back in Novemeber 2021, it is still an active threat since. As recently as May 2026, new Emotet samples continue to appear in malware analysis platforms, predominantly delivered via malicious Word documents with macros, consistent with it's established delivery methods.
- **Primary targets:** Financial Sector
- **Notable campaigns:** There are many notable campaigns that can be traced back to Emotet, just a few to name would be the **Healthcare Sector, USA (2023)**, ["Emotet campaigns delivered payloards to healthcare providers, compromising sensitive systems and prompting alerts from U.S authorities"](https://www.radware.com/cyberpedia/bot-management/emotet-anatomy-examples-and-defense/#EmotetHistory)

---

## 3. Tactics, Techniques & Procedures (TTPs)

| Tactic | Technique | ATT&CK ID | Notes |
|---|---|---|---|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | Malicious Word docs with macros |
| Execution | User Execution | T1204 | User must open attachment |
| Persistence | Registry Run Keys / Startup Folder | T1547.001 | |
| Command & Control | Encrypted Channel | T1573 | |
| | | | |
| | | | |

*Fill remaining rows using attack.mitre.org/software/S0367*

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
