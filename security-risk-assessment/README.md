# Security Risk Assessment Report

## Project Overview

**Objective:** Conducted a security assessment of a social media organization following a major data breach, identified four critical network vulnerabilities, and delivered hardening recommendations to prevent future incidents and strengthen the organization's security posture.

**Skills Demonstrated:** Vulnerability assessment, security risk analysis, network security hardening, remediation recommendations, threat mitigation strategies, security best practices implementation.

**Frameworks and Standards:** NIST Cybersecurity Framework principles, NIST password policy recommendations, industry security hardening standards, defense-in-depth security practices.

## Scenario

A social media organization recently experienced a major data breach that compromised customer personal information, including names and addresses. Following this incident, the organization commissioned a security assessment to identify vulnerabilities and implement hardening measures to prevent future breaches. 

During the network inspection, four critical vulnerabilities were discovered:

1. **Shared Passwords** — Employees share passwords across accounts, eliminating individual accountability and making it difficult to track who accessed what resources.

2. **Default Database Admin Password** — The administrative password for the organization's database remains set to its default value, which is publicly known and easily accessible to potential attackers.

3. **Unconfigured Firewalls** — Firewalls are not configured with rules to filter incoming and outgoing traffic, leaving the network exposed to unauthorized or malicious communication.

4. **No Multifactor Authentication (MFA)** — The organization does not use MFA, meaning user accounts rely solely on passwords for access verification, making them vulnerable to brute force and credential-based attacks.

Without immediate action to address these vulnerabilities, the organization faces significant risk of experiencing another data breach or suffering additional security incidents. The following hardening measures are recommended to address each vulnerability and strengthen the organization's overall security posture.

## Part 1: Recommended Hardening Measures

Three hardening tools and methods the organization can implement to address these vulnerabilities are:

- Enforcing a strong password policy
- Configuring and regularly maintaining firewall rules
- Implementing Multi-Factor Authentication (MFA)

A strong password policy can include requirements for increasing password complexity, enforcing a minimum password length, prohibiting password sharing among employees, and mandating that default passwords be changed. It can also include rules limiting the number of failed login attempts.

Firewall configuration and maintenance involves setting up rules to filter incoming and outgoing network traffic, and regularly reviewing and updating these rules to keep them effective against new threats.

Multi-Factor Authentication (MFA) requires a user to verify their identity in two or more ways before accessing a system or network. MFA options include a PIN, security badge, one-time passcode (OTP), fingerprint, and others.

## Part 2: Recommendations and Justification

Enforcing a strong password policy within the organization will make it more difficult for malicious actors who want to access the network. The policy should include frequent password updates, and should prohibit the use of default passwords, previously used passwords, and shared passwords among employees. By eliminating these weak points, this policy resolves both the password-sharing habit among employees and the unused default admin password that left the database exposed.

Configuring the firewall helps protect the network from unauthorized or malicious traffic. The firewall should be set up with rules that only allow approved traffic to pass through, while blocking unknown or suspicious traffic by default. These rules should also be reviewed and updated regularly to keep pace with new and evolving threats. By filtering traffic in both directions, this configuration removes the unrestricted access that previously left the network exposed.

Multi-Factor Authentication requires a user to verify their identity using two or more independent methods before gaining access to a system or network, rather than relying on a password alone. This could include a combination of a PIN, a one-time passcode (OTP) sent to a registered device, a security badge, or a fingerprint scan. Implementing MFA across employee accounts directly addresses the absence of MFA identified in this assessment, and adds a critical layer of protection even if a password is ever guessed, reused, or shared - since an attacker would still need the second factor to gain access.
