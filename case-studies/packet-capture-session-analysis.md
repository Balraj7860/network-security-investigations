# Packet Capture and Session Analysis

**Environment:** Authorized academic lab and instructor-provided PCAP  
**Tools:** Wireshark, TShark, Dumpcap, NetworkMiner  
**Focus:** Protocol decoding, encrypted streams, sessions, and artifacts

## Investigation Question

What can packet and session metadata establish when application content is
encrypted?

## Analysis Workflow

1. Captured and read traffic with Dumpcap and TShark.
2. Reviewed frame, Ethernet, IP, and ICMP fields using a full packet decode.
3. Applied host, protocol, and port filters in Wireshark.
4. Followed a TCP stream to test whether application content was readable.
5. Loaded a supplied PCAP into NetworkMiner to review hosts, sessions, DNS,
   and extracted artifacts.
6. Recorded cryptographic hashes for an extracted certificate artifact.

## Encrypted Stream Finding

Following the TCP stream exposed byte-level communication and limited protocol
metadata, but the application payload was not readable as plaintext. The
evidence supported the presence of encrypted communication; it did not support
a claim that the content had been decrypted.

![Wireshark encrypted TCP stream review](../evidence/wireshark-encrypted-tcp-stream.png)

## Artifact Finding

NetworkMiner extracted certificate metadata from the supplied PCAP. Recording
MD5, SHA1, and SHA256 values created stable identifiers for the artifact and a
repeatable way to compare it with other evidence.

![NetworkMiner certificate artifact hashes](../evidence/networkminer-certificate-hash.png)

## Problems and Limitations

- Encryption limited direct inspection of application content.
- Passive-analysis tools provided different views of the same evidence and
  required careful correlation.
- A hash identifies an artifact but does not establish whether it is malicious.
- Public portfolio evidence must exclude raw PCAP data and unnecessary host
  identifiers.

## Recommended Next Actions

1. Record the source PCAP hash before analysis.
2. Build a timeline across DNS, sessions, and extracted artifacts.
3. Correlate certificate metadata with trusted external references.
4. Document filters and exported evidence so the analysis is repeatable.

## What This Demonstrates

- Packet and protocol analysis
- Recognition of encryption boundaries
- Passive session and artifact review
- Evidence identification and reproducibility

