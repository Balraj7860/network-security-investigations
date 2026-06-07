# Network Traffic Triage

**Environment:** Authorized academic lab  
**Tools:** tcpdump, Nmap, Linux shell utilities  
**Focus:** Fast traffic summarization, suspicious-pattern review, and limits

## Investigation Question

What useful leads can be extracted quickly from a packet capture before deeper
protocol analysis?

## Evidence Preparation

I captured network traffic with `tcpdump`, preserved the PCAP, and converted a
readable copy for initial command-line triage.

```bash
sudo tcpdump -i eth0 -w capture.pcap
tcpdump -nn -r capture.pcap > capture.txt
```

The collection contained **6,358 captured packets**.

![Packet capture and conversion workflow](../evidence/tcpdump-capture-and-conversion.png)

## Initial Triage

I used shell pipelines to identify frequent sources and destination services,
then tested for SYN packets:

```bash
cut -d ' ' -f3 capture.txt | cut -d '.' -f1-4 | sort | uniq -c | sort -nr | head
cut -d ' ' -f5 capture.txt | cut -d '.' -f5 | sort | uniq -c | sort -nr | head
grep "Flags [S]" capture.txt | wc -l
```

![Shell-based traffic summary](../evidence/shell-traffic-summary.png)

## Observations

- Frequent local-network discovery and name-resolution traffic appeared in
  the sample.
- Repeated ARP requests were a useful lead for possible host discovery.
- An uncommon external destination port stood out from the more typical
  encrypted web traffic.
- The exact SYN-counting command returned zero matches.

## Assessment

The repeated ARP activity and uncommon destination port deserved review, but
neither proved malicious behavior by itself. ARP sweeps can come from
authorized discovery tools, and an unusual port can support a legitimate
application.

The zero SYN count also required caution. It may reflect the traffic sample,
but it may also reflect brittle text matching rather than the absence of TCP
connection attempts.

## Problems and Limitations

- Plain-text field extraction produced noisy values and service-name tokens.
- String matching against tcpdump output is sensitive to formatting.
- Counts without a time window or baseline do not establish malicious intent.

## Recommended Next Actions

1. Use structured TShark fields instead of parsing display text.
2. Filter ARP requests by source and time to measure scan behavior.
3. Review the uncommon destination with DNS, process, and flow context.
4. Compare activity against an expected lab baseline.

## What This Demonstrates

- PCAP preservation and initial triage
- Command-line traffic summarization
- Suspicious-pattern identification
- False-positive awareness and evidence limitations

