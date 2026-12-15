# Security Findings — Network Traffic Monitoring

## Investigation details
- Date/time: [enter capture date and time]
- Analyst: [your name]
- Capture file: `lab_capture.pcapng`
- Capture interface: [confirm interface]
- Lab subnet: `192.168.206.0/24`
- Kali: `192.168.206.128`
- Metasploitable 2: `192.168.206.129`

## Scope and method
Traffic was captured and analyzed in an authorized VMware lab using Wireshark, TShark, and/or tcpdump. Analysis included protocol identification, endpoint review, TCP flag inspection, DNS/HTTP/TLS filtering, and review of potentially unusual patterns.

## Findings log
Complete this table only with observations verified in your capture.

| ID | Observation | Evidence (frame/filter) | Risk / impact | Confidence | Recommendation |
|---|---|---|---|---|---|
| F-01 | [e.g. HTTP traffic observed, if confirmed] | [frame number and filter] | [describe realistic exposure] | [Low/Med/High] | Use HTTPS where applicable; avoid transmitting secrets in plaintext |
| F-02 | [unexpected port or service, if confirmed] | [frame number / endpoint / port] | [explain why it matters] | [Low/Med/High] | Validate service necessity and restrict access |
| F-03 | [repeated connection attempts or other pattern, if confirmed] | [frames, source, destination, pattern] | [possible impact] | [Low/Med/High] | Investigate source and correlate with expected lab activity |

## Protocol observations
- DNS: [count / domains / whether queries and responses appear]
- TCP: [count / endpoints / connection behavior]
- HTTP: [requests, hosts, methods, visible data if any]
- TLS: [handshakes / metadata / note encrypted payload]
- ICMP: [ping or diagnostic activity]
- Other: [protocols identified in protocol hierarchy]

## Limitations
- A packet capture represents only traffic visible at the capture point and during the capture window.
- Encrypted application content generally cannot be read without appropriate session keys.
- Suspicious indicators are not proof of malicious activity by themselves.
- Findings must be validated against the actual PCAP and lab activity.

## Overall conclusion
[Summarize what the capture establishes, any confirmed security concerns, and what additional evidence or monitoring would be needed.]

## Remediation priorities
1. [Priority action supported by findings]
2. [Priority action supported by findings]
3. [Additional monitoring or hardening]

