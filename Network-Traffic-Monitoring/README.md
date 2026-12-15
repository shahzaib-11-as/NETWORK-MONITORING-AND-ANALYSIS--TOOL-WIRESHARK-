# Network Traffic Monitoring & Analysis

**Project level:** Beginner  
**Domain:** Network Security / Cybersecurity  
**Tools:** Wireshark, TShark, tcpdump  
**Lab:** Kali Linux + Metasploitable 2 in VMware (isolated lab network)

## Objective
Capture and inspect network traffic in an authorized lab, identify protocols and communication patterns, investigate potentially unusual activity, and document evidence and security recommendations.

## Lab topology
- Kali Linux monitoring system: `192.168.206.128`
- Metasploitable 2 target: `192.168.206.129`
- Lab subnet: `192.168.206.0/24`
- Interface used for capture: `eth0` (verify with `ip addr` before running commands)

## Workflow
1. Verify connectivity and interfaces.
2. Capture lab traffic using TShark, Wireshark, or tcpdump.
3. Inspect protocol distribution and packet details.
4. Filter DNS, TCP, HTTP, TLS, ICMP, and target-related traffic.
5. Investigate unusual ports, repeated connection attempts, retransmissions, and plaintext exposure.
6. Document evidence and conclusions in the report and findings file.

## Key commands
See [`commands/tshark_filters.txt`](commands/tshark_filters.txt) for a reusable command/filter collection.

## Evidence
- PCAP/PCAPNG capture: place your actual capture in `captures/`.
- Screenshots: add your captured Wireshark images to `screenshots/`.
- Network topology: see `diagrams/network_topology.png`.
- Analysis report: see `reports/Network_Traffic_Analysis.pdf`.
- Findings: see `findings/security_findings.md`.

## Important note
This repository contains a report template and example investigation guidance. Replace placeholders and example observations with results verified from your own capture. Do not claim a finding unless your PCAP or screenshots support it. Keep vulnerable lab machines isolated and remove sensitive data from captures before publishing.
