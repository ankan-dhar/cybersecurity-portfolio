# Security Audit Checklist - Botium Toys

## Project Overview

**Objective:** Performed a comprehensive security controls and compliance audit for Botium Toys, identifying key gaps and delivering actionable recommendations to strengthen the company’s security posture.

**Skills Demonstrated:**  Security auditing, risk assessment, compliance assessment, security recommendations.

**Frameworks and Standards:** NIST Cybersecurity Framework (concepts), PCI DSS, GDPR, SOC Controls.

## Scenario 

Botium Toys is a fictional toy company developed as part of the Google Cybersecurity Professional Certificate program. Based on the company’s documented IT assets and existing security practices, I evaluated its security controls, assessed compliance with key data protection standards, and delivered recommended actions to the IT manager to remediate the vulnerabilities identified during the audit.

[View full risk assessment report](./Botium%20Toys_%20Scope,%20goals,%20and%20risk%20assessment%20report.pdf)

## Controls Assessment Checklist

| Control | Status | 
| --- | --- |
| Least Privilege | Not in place |
| Disaster recovery plans | Not in place |
| Password policies | Not in place |
| Separation of duties | Not in place |
| Firewall | In place |
| Intrusion detection system (IDS) | Not in place |
| Backups | Not in place |
| Antivirus software | In place |
| Manual monitoring, maintenance, and intervention for legacy systems | Not in place |
| Encryption | Not in place |
| Password management system | Not in place |
| Locks (offices, storefront, warehouse) | In place |
| Closed-circuit television (CCTV) surveillance | In place |
| Fire detection/prevention (fire alarm, sprinkler system, etc.) | In place |

## Compliance Checklist

### Payment Card Industry Data Security Standard (PCI DSS)

| Best Practice | Status |
|---|---|
| Only authorized users have access to customers' credit card information | Not in place |
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment | Not in place |
| Implement data encryption procedures to better secure credit card transaction touchpoints and data | Not in place |
| Adopt secure password management policies | Not in place |

### General Data Protection Regulation (GDPR)

| Best Practice | Status |
|---|---|
| E.U. customers' data is kept private/secured | Not in place |
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach | In place |
| Ensure data is properly classified and inventoried | Not in place |
| Enforce privacy policies, procedures, and processes to properly document and maintain data | In place |

### System and Organizations Controls (SOC type 1, SOC type 2)

| Best Practice | Status |
|---|---|
| User access policies are established | Not in place |
| Sensitive data (PII/SPII) is confidential/private | Not in place |
| Data integrity ensures the data is consistent, complete, accurate, and has been validated | In place |
| Data is available to individuals authorized to access it | Not in place |

## Recommendations
Botium Toys should prioritize implementing stronger security controls to reduce risks to the company’s assets and sensitive customer information. The organization should establish proper access controls through least privilege, separation of duties, and a centralized password management system with stronger complexity requirements. Sensitive data should be protected through encryption, and critical information should be secured with regular backups and a disaster recovery plan. Additionally, implementing an intrusion detection system (IDS), improving asset management, establishing a regular monitoring and maintenance schedule for legacy systems, and ensuring compliance with standards such as PCI DSS and GDPR will help strengthen the organization’s security posture.
