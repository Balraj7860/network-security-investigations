# Network Security Investigations

Sanitized case studies from authorized academic labs completed during my
Network Cybersecurity course at Douglas College.

These reports show how I approach a security question: preserve evidence,
form a hypothesis, test it with the available telemetry, document limitations,
and avoid claiming more than the evidence supports.

> **Scope:** All activity was performed in instructor-approved lab
> environments using Kali Linux, Security Onion, Metasploitable, and supplied
> packet captures. Identifiers and unnecessary raw artifacts are excluded from
> this public portfolio.

## Investigation Portfolio

| Case study | Security question | Tools |
| --- | --- | --- |
| [Splunk SSH Activity Investigation](case-studies/splunk-ssh-activity-investigation.md) | Did the collected telemetry support a failed-password attack finding? | Splunk, syslog, Kali Linux, Metasploitable |
| [Network Traffic Triage](case-studies/network-traffic-triage.md) | What can fast command-line summaries reveal, and where can they mislead? | tcpdump, Nmap, Linux shell utilities |
| [Packet Capture and Session Analysis](case-studies/packet-capture-session-analysis.md) | What can be established from packet, stream, session, and artifact metadata? | Wireshark, TShark, Dumpcap, NetworkMiner |

## Evidence-Driven Method

1. Define the question and expected observable behavior.
2. Collect or receive the relevant telemetry.
3. Preserve the source evidence and document the analysis method.
4. Separate observations from interpretations.
5. Test alternative explanations and note data gaps.
6. Record the finding, confidence, limitations, and next action.

## Skills Demonstrated

- Packet capture and protocol analysis
- Basic SIEM search and telemetry validation
- Network discovery and traffic summarization
- TLS stream interpretation and artifact hashing
- Investigation notes, limitations, and false-positive awareness

## Portfolio Notes

This repository is a rewritten, sanitized portfolio based on completed
coursework. It is not a copy of assignment instructions and does not represent
professional employment experience.

