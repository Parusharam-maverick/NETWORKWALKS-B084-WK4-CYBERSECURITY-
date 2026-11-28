# NETWORKWALKS-B084-WK4-CYBERSECURITY
# 🔐 NetworkWalks — Week 4
## 🏥 Black-Box Web Application Penetration Testing

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Kali Linux](https://img.shields.io/badge/OS-Kali_Linux-black)
![NetworkWalks](https://img.shields.io/badge/Training-NetworkWalks-green)
![Ethical Hacking](https://img.shields.io/badge/Security-Ethical_Hacking-orange)

| Project Information | Details |
|---|---|
| 👨‍💻 Repository Maintainer | KATAM PARUSHARAMUDU |
| 🏫 Program | NetworkWalks Cybersecurity Training Program |
| 🏥 Case Study | Mediroza General Hospital |
| 🔍 Assessment Type | Black-Box Penetration Testing |
| 📅 Documentation Date | 29 November 2026 |
| 💻 GitHub | [Parusharam-maverick](https://github.com/Parusharam-maverick) |
| 📄 Reference Assessment Author | Kawtar MIRIDI |

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Scope](#-scope)
- [Methodology](#-methodology)
- [Tools and Technologies](#-tools-and-technologies)
- [Project Milestones](#-project-milestones)
- [Risk Assessment](#-risk-assessment)
- [Security Recommendations](#-security-recommendations)
- [Technical Skills](#-technical-skills)
- [Repository Structure](#-repository-structure)
- [Conclusion](#-conclusion)
- [Disclaimer](#-disclaimer)

---

## 🎯 Project Overview

This repository presents an educational cybersecurity case study based on
Week 4 of the NetworkWalks Cybersecurity Training Program, focusing on
black-box web application penetration testing.

The case study examines the security of a hospital web application,
including authentication mechanisms, publicly accessible resources,
document protection, and database security.

The primary purpose is to understand real-world cybersecurity risks,
vulnerability assessment methodologies, evidence-based reporting,
and defensive security practices.

---

## 🎯 Objectives

- Understand external reconnaissance and information gathering.
- Identify publicly exposed network services.
- Study web application security vulnerabilities.
- Evaluate authentication and access-control mechanisms.
- Understand SQL injection and its security implications.
- Evaluate password protection for confidential documents.
- Study risks associated with exposed database backups.
- Classify vulnerabilities according to severity.
- Develop professional cybersecurity documentation.
- Recommend effective security remediation strategies.

---

## 📌 Scope

| Parameter | Description |
|---|---|
| Assessment Type | Black-Box Web Application Testing |
| Environment | NetworkWalks Training Case Study |
| Testing Approach | External and Unauthenticated |
| Project Duration | Week 4 |
| Focus Area | Web Application Security |
| Purpose | Educational and Defensive Security |

### Rules of Engagement

- Testing must be limited to explicitly authorised systems.
- No denial-of-service attacks.
- No social engineering.
- No unauthorised access to third-party systems.
- Sensitive information must not be publicly disclosed.

---

## 🔬 Methodology

The case study follows a structured penetration testing methodology.

```mermaid
flowchart TD
    A[Reconnaissance] --> B[Network Discovery]
    B --> C[Content Discovery]
    C --> D[Authentication Security Assessment]
    D --> E[Document Security Analysis]
    E --> F[Data Exposure Assessment]
    F --> G[Vulnerability Classification]
    G --> H[Remediation Recommendations]
    H --> I[Professional Reporting]
```

| Phase | Description |
|---|---|
| 01 — Reconnaissance | Domain and infrastructure information gathering |
| 02 — Network Discovery | Identification of exposed network services |
| 03 — Content Discovery | Analysis of publicly accessible resources |
| 04 — Application Security | Authentication and input-handling assessment |
| 05 — Document Security | Evaluation of password protection |
| 06 — Data Exposure | Assessment of insecure data storage |
| 07 — Reporting | Risk classification and remediation |

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| 🐉 Kali Linux | Cybersecurity assessment environment |
| 🌐 Nmap | Network scanning and service discovery |
| 🧭 dig | DNS resolution and enumeration |
| 📡 cURL | HTTP request and response analysis |
| 🖥️ Web Browser | Manual web application assessment |
| 🔍 ffuf | Web content discovery |
| 🐍 Python | Automation and result validation |
| 🔑 pdf2john | PDF password-security analysis |
| 🔐 John the Ripper | Offline password-strength assessment |
| 📚 Wordlists | Password-security evaluation |

---

## 🚀 Project Milestones

| Milestone | Description |
|---|---|
| 🔴 M1 | Reconnaissance and Authentication Security |
| 🟠 M2 | Document Protection Assessment |
| 🟡 M3 | Critical Data Exposure Analysis |
| 🟢 M4 | Professional Security Reporting |

---

## 🔎 Milestone 1 — Initial Access Assessment

This milestone focuses on understanding the external attack surface
and evaluating the security of web application authentication.

### Areas Covered

- DNS enumeration.
- Network service discovery.
- Website reconnaissance.
- Public resource inspection.
- Authentication security analysis.
- SQL injection vulnerability analysis.

### Key Security Lessons

Improper handling of user-controlled input can introduce SQL injection
vulnerabilities and potentially compromise authentication mechanisms.

Publicly accessible configuration information should never be treated
as an effective access-control mechanism.

---

## 🔓 Milestone 2 — Document Security Assessment

This milestone examines the effectiveness of password protection used
to secure confidential PDF documents.

### Areas Covered

- PDF encryption concepts.
- Password-strength evaluation.
- Offline password-security analysis.
- Weak password patterns.
- Confidential document protection.

### Security Impact

Weak passwords can significantly reduce the effectiveness of document
encryption and potentially expose confidential information.

### Recommended Controls

- Strong and unique passwords.
- Secure password distribution.
- Modern encryption mechanisms.
- Authenticated document-download portals.
- Access monitoring and logging.

---

## 💾 Milestone 3 — Critical Data Exposure

This milestone examines the risks associated with improperly secured
legacy resources and database backups.

### Areas Covered

- Directory exposure.
- Legacy application resources.
- Insecure backup storage.
- Information disclosure.
- Data confidentiality.
- Automated content discovery.
- Validation of false-positive results.

### Potential Business Impact

- Exposure of confidential information.
- Loss of employee and customer privacy.
- Financial and operational consequences.
- Reputational damage.
- Regulatory compliance concerns.

---

## 📄 Milestone 4 — Professional Reporting

The final milestone focuses on documenting cybersecurity findings
in a structured and professional format.

### Report Components

- Executive summary.
- Assessment scope.
- Rules of engagement.
- Testing methodology.
- Security findings.
- Evidence documentation.
- Risk classification.
- Business impact analysis.
- Remediation recommendations.
- Conclusion.

---

## 🚨 Risk Assessment

The following classifications are based on the reference assessment.

| ID | Security Finding | Severity |
|---|---|---|
| F1 | DNS and Network Service Discovery | 🟢 Low |
| F2 | Information Disclosure through robots.txt | 🟡 Medium |
| F3 | SQL Injection and Authentication Bypass | 🔴 Critical |
| F4 | Weak PDF Password Protection | 🟠 High |
| F5 | Exposed Legacy Database Backup | 🔴 Critical |
| F6 | Exposed Legacy and Administrative Resources | 🟡 Medium |

### Risk Distribution

| Severity | Findings |
|---|---:|
| 🔴 Critical | 2 |
| 🟠 High | 1 |
| 🟡 Medium | 2 |
| 🟢 Low | 1 |
| **Total** | **6** |

### Overall Reference Assessment Risk: 🔴 CRITICAL

The most significant risks documented in the reference assessment
involve authentication weaknesses and insecure database backup storage.

---

## 🛡️ Security Recommendations

### 🔴 Critical Priority

- Implement parameterised SQL queries.
- Avoid direct concatenation of user input into database queries.
- Strengthen authentication and authorisation mechanisms.
- Remove confidential backups from publicly accessible directories.
- Enforce server-side access controls.

### 🟠 High Priority

- Implement strong and unique document passwords.
- Use secure encryption mechanisms.
- Protect confidential documents through authenticated portals.
- Monitor unusual authentication and download activities.

### 🟡 Medium Priority

- Disable unnecessary directory indexing.
- Secure legacy application resources.
- Review publicly accessible files.
- Reduce unnecessary information disclosure.
- Conduct periodic authorised vulnerability assessments.

### 🔵 General Security Improvements

- Implement defence-in-depth security.
- Follow secure coding practices.
- Maintain updated software and security patches.
- Apply the principle of least privilege.
- Implement centralised security monitoring.
- Maintain secure backup-management policies.

---

## 🔒 CIA Triad Analysis

| Security Principle | Potential Impact |
|---|---|
| Confidentiality | Unauthorised disclosure of sensitive information |
| Integrity | Potential unauthorised modification of application data |
| Availability | Potential disruption of application services |

The CIA Triad provides a fundamental framework for understanding
the impact of cybersecurity vulnerabilities.

---

## 💡 Technical Skills

| Category | Skills Covered |
|---|---|
| Reconnaissance | DNS enumeration and information gathering |
| Network Security | Port scanning and service discovery |
| Web Security | HTTP analysis and authentication security |
| Vulnerability Assessment | Security weakness identification |
| Password Security | Password-strength analysis |
| Python | Automation and data validation |
| Risk Management | Vulnerability severity classification |
| Documentation | Professional penetration testing reports |
| Defensive Security | Remediation and secure configuration |

---

## 📁 Repository Structure

Suggested repository organisation:

```text
NetworkWalks-Week4-Pentest/
│
├── README.md
│
├── report/
│   └── sanitized_assessment_report.pdf
│
├── screenshots/
│   ├── 01-reconnaissance/
│   ├── 02-content-discovery/
│   ├── 03-authentication-security/
│   ├── 04-document-security/
│   ├── 05-data-exposure/
│   └── 06-validation/
│
├── scripts/
│   └── validation.py
│
└── documentation/
    └── remediation.md
```

Only publish sanitised evidence and files that you are authorised
to distribute.

---

## 📚 Learning Outcomes

This cybersecurity case study demonstrates the importance of:

- Understanding real-world web application vulnerabilities.
- Identifying insecure authentication mechanisms.
- Evaluating data confidentiality risks.
- Recognising weak password protection.
- Understanding secure database and backup management.
- Preparing professional vulnerability assessment reports.
- Developing practical defensive security knowledge.

---

## 📝 Conclusion

Black-box penetration testing is an important cybersecurity methodology
for evaluating externally accessible applications.

The NetworkWalks Week 4 case study highlights the importance of secure
authentication, input validation, document protection, access controls,
and secure backup management.

The documented findings demonstrate how multiple security weaknesses
can contribute to significant confidentiality and organisational risks.

Regular authorised security assessments and proactive remediation
are essential for maintaining a strong cybersecurity posture.

---

## 👨‍💻 Repository Maintainer

### KATAM PARUSHARAMUDU

🎓 B.Tech — Computer Science and Engineering (AI & ML)

💻 Interests: Artificial Intelligence, Machine Learning,
Cybersecurity, Software Engineering and Automation.

[![GitHub](https://img.shields.io/badge/GitHub-Parusharam--maverick-black?logo=github)](https://github.com/Parusharam-maverick)

---

## 📖 Acknowledgement

- NetworkWalks Cybersecurity Training Program.
- Original reference assessment by Kawtar MIRIDI.
- Open-source cybersecurity tools and communities.

---

## ⚠️ Disclaimer

This repository is intended strictly for educational, research,
and defensive cybersecurity purposes.

The reference findings are not presented as independently verified
personal testing results.

Never perform penetration testing against any system without explicit
prior written authorisation from its owner.

Confidential medical records, personal information, passwords,
database contents, and unredacted sensitive evidence must not be
published in this repository.

---

<div align="center">

### 🔐 NetworkWalks Cybersecurity Training — Week 4

**Maintained by KATAM PARUSHARAMUDU**

⭐ Star this repository if you find it useful!

**Learn • Explore • Secure • Innovate**

</div>
