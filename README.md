# Network Traffic Analysis Using Wireshark

## Overview

This project demonstrates a practical network traffic investigation conducted using Wireshark. The objective was to analyze captured network traffic, identify communication patterns, investigate suspicious activities, and validate findings using external threat intelligence.

The investigation focused on DNS analysis, TCP communication review, endpoint identification, packet stream inspection, and threat validation techniques commonly performed by SOC Analysts, Threat Hunters, and Blue Team professionals.

---

## Objectives

* Analyze captured network traffic
* Identify DNS queries and domain communications
* Inspect TCP conversations and packet flows
* Investigate suspicious network activity
* Validate domains and indicators using threat intelligence
* Document findings and security observations
* Develop practical packet analysis skills

---

## Tools Used

| Tool                | Purpose                                   |
| ------------------- | ----------------------------------------- |
| Wireshark           | Packet capture and traffic analysis       |
| VirusTotal          | Threat intelligence and reputation checks |
| TCP Stream Analysis | Session inspection                        |
| Endpoint Statistics | Host communication analysis               |

---

## Investigation Methodology

### Phase 1: Traffic Inspection

The packet capture was imported into Wireshark for detailed analysis. Initial observations focused on identifying active protocols, communication frequency, and network behavior patterns.

Activities performed:

* Packet capture review
* Protocol identification
* Traffic categorization
* Host communication mapping

---

### Phase 2: DNS Analysis

DNS traffic was examined to understand domain resolution activity occurring within the network.

Analysis included:

* DNS query inspection
* Domain lookup identification
* Suspicious domain detection
* Reputation verification using VirusTotal

Key observations:

* Multiple DNS requests were generated during the capture
* Several domains required further validation
* Domain reputation checks assisted in determining risk levels

---

### Phase 3: TCP Communication Analysis

TCP traffic was reviewed to understand communication between internal and external hosts.

Activities included:

* Verification of TCP handshakes
* Connection establishment review
* Session tracking
* Communication pattern analysis

TCP Investigation Focus:

* SYN packets
* SYN-ACK responses
* ACK confirmations
* Session establishment behavior

---

### Phase 4: Endpoint Analysis

Endpoint statistics were used to identify systems participating in network communications.

Investigation included:

* Internal host identification
* External IP analysis
* Communication frequency review
* Identification of unusual connections

Benefits:

* Visibility into network communication patterns
* Detection of potentially suspicious external communications
* Identification of high-activity systems

---

### Phase 5: Top Talkers Analysis

Traffic statistics were reviewed to determine which hosts generated the highest volume of traffic.

Analysis objectives:

* Identify top communicating hosts
* Detect abnormal traffic volume
* Investigate unusual network behavior

Findings provided valuable insight into network usage patterns and active systems.

---

### Phase 6: TCP Stream Analysis

Wireshark’s Follow TCP Stream feature was utilized to reconstruct communication sessions.

Activities:

* Stream reconstruction
* Payload inspection
* Session behavior analysis
* Communication verification

This process allowed deeper visibility into packet-level interactions and communication content.

---

## Suspicious Activity Investigation

The following indicators were reviewed during the investigation:

### Suspicious DNS Activity

* Unusual domain lookups identified
* Domains verified using threat intelligence

### External Communications

* Multiple external connections observed
* Communication patterns reviewed for anomalies

### Endpoint Behavior

* Host activity analyzed
* Communication frequency assessed

### Traffic Volume Analysis

* High-volume endpoints investigated
* Potential abnormal behavior reviewed

---

## Key Findings

* DNS analysis revealed several domains requiring external validation
* TCP communication showed active interaction between multiple hosts
* Endpoint analysis provided visibility into communication patterns
* Stream analysis enabled detailed inspection of network sessions
* Threat intelligence assisted in validating suspicious indicators

---

## Security Recommendations

* Continuously monitor DNS traffic for suspicious queries
* Implement threat intelligence integration for domain validation
* Review unusual outbound communications
* Establish network baselines for anomaly detection
* Monitor high-volume endpoints for abnormal behavior
* Utilize packet analysis as part of incident response procedures
* Deploy SIEM monitoring for continuous visibility

---

## Skills Demonstrated

* Network Traffic Analysis
* Wireshark Packet Inspection
* DNS Investigation
* TCP Analysis
* Endpoint Identification
* Threat Intelligence Validation
* Security Monitoring
* Blue Team Operations
* Incident Investigation
* SOC Analyst Methodology

---

## Conclusion

This project demonstrates the practical application of network traffic analysis techniques using Wireshark. Through DNS investigation, TCP communication analysis, endpoint profiling, and threat intelligence validation, valuable insight was gained into network behavior and potential security risks.

The exercise strengthened essential SOC Analyst and Blue Team skills by providing hands-on experience in packet analysis, threat investigation, and network monitoring.

---

## Author

Muhammad Talha

Cybersecurity Student | SOC Analyst Enthusiast | Threat Hunting | DFIR | Cloud Security
