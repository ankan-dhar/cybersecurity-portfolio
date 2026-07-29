# Incident Report Analysis

## Project Overview

**Incident Type:** Denial of Service (DoS) Attack — ICMP Flood

**Affected Asset:** Internal network services and availability

**Root Cause:** Unconfigured firewall allowing unfiltered ICMP traffic into the network

**Objective:** Analyzed a Denial of Service (DoS) attack using the NIST Cybersecurity Framework (CSF) to examine the incident across governance, identification, protection, detection, response, and recovery, and to recommend improvements that strengthen the organization's overall security posture.

**Skills Demonstrated:** Incident analysis, network security analysis, risk assessment, security documentation, NIST CSF application.

**Frameworks and Standards:** NIST Cybersecurity Framework (CSF)

## Scenario

As a cybersecurity analyst for a multimedia company offering web design, graphic design, and social media marketing services to small businesses, I was tasked with analyzing a Denial of Service (DoS) attack that had compromised the internal network for two hours.

During the incident, network services suddenly stopped responding due to an incoming flood of ICMP packets, preventing normal internal traffic from accessing network resources. The incident management team responded by blocking incoming ICMP packets, taking non-critical services offline, and restoring critical services.

Investigation revealed that a malicious actor exploited an unconfigured firewall to send a flood of ICMP pings into the network, overwhelming it through a DoS attack. To address the incident, the network security team implemented the following measures:

- A new firewall rule to limit the rate of incoming ICMP packets
- Source IP address verification to check for spoofed IP addresses on incoming ICMP packets
- Network monitoring software to detect abnormal traffic patterns
- An IDS/IPS system to filter suspicious ICMP traffic

Using this incident as the foundation, I applied the National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF) to analyze the event across all six core functions and develop a broader security improvement strategy.

## NIST CSF Analysis

### Summary

The company experienced a security event in which a malicious actor overwhelmed the company's network through a Denial of Service (DoS) attack, sending a flood of ICMP packets via an unconfigured firewall that disrupted normal network services for two hours. Internal traffic was unable to access network resources during the attack. The company's cybersecurity team responded by blocking incoming ICMP packets, taking non-critical services offline, and restoring critical services.

### Govern

This incident exposed a governance gap: the company had no formal policy assigning ownership for reviewing firewall configurations, which is why the unconfigured firewall went unnoticed until a flood of ICMP packets exploited it. Leadership should establish a cybersecurity risk management strategy that defines who is accountable for firewall and network device reviews and how often they are reported upward, so similar gaps are caught before an attack rather than after. Since the company depends on continuous network uptime to deliver web design, graphic design, and social media services to clients, network security should be explicitly weighed when leadership allocates resources and sets business priorities.

### Identify

The unconfigured firewall was the key asset that failed to filter the incoming ICMP traffic, allowing the flood to reach internal systems. This exposed all network-dependent services supporting the company's web design, graphic design, and social media operations, along with the internal staff who rely on them. Regular audits of firewall configurations and network device settings are needed to catch similar gaps before they can be exploited.

### Protect

Because the firewall was left unconfigured, non-trusted sources like the flood of ICMP packets were not being blocked. A new firewall rule now limits the rate of incoming ICMP packets, and source IP verification checks for spoofed addresses, directly closing the gap identified earlier. Employees and IT staff should also receive training and awareness on this incident so they can recognize and help prevent similar attacks in the future.

### Detect

The company's cybersecurity team implemented network monitoring software to detect abnormal traffic patterns, such as the ICMP flood that occurred earlier. They also implemented an IDS/IPS system to filter out ICMP traffic showing suspicious characteristics before it can overwhelm the network. Together, these tools help the team identify similar attacks faster and respond before services are disrupted.

### Respond

When the ICMP flood was detected, the company's cybersecurity team responded by blocking incoming ICMP packets to stop the flood at its source and taking non-critical services offline to reduce strain on the network. Critical services were then restored once the threat was contained. This response should be documented as a formal action plan so the team can react even faster if a similar attack happens again.

### Recover

Once the ICMP flood was blocked and the firewall reconfigured, critical services were restored and non-critical services were brought back online, returning the network to normal operation. The company should verify that no data was lost or corrupted during the disruption, since a DoS attack primarily affects availability rather than data integrity, but confirmation is still needed. The recovery process should be reviewed to build a documented plan specifically for handling ICMP flood or similar DoS attacks, so restoration can happen faster if it happens again, and staff should be informed once the network is confirmed stable.
