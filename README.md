# Network Traffic Analysis and Suspicious Activity Detection using Wireshark

## Project Overview

This project demonstrates practical network traffic analysis using Wireshark in a controlled home lab environment.

The objective was to understand network communication patterns, inspect packet-level information, and identify characteristics of potentially suspicious network activity.

Two practical investigations were performed:

1. DNS and QUIC Traffic Analysis
2. TCP SYN Port Scan Analysis

## Project Objectives

- Capture and analyse network traffic using Wireshark.
- Identify DNS queries and responses.
- Examine IPv6 communication.
- Understand QUIC traffic and TLS 1.3 Client Hello activity.
- Identify TCP SYN scan patterns.
- Apply Wireshark display filters.
- Interpret packet-level findings in a security investigation context.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Packet capture and network traffic analysis |
| Nmap 7.98 | Controlled TCP SYN port scanning |
| tcpdump | Packet capture in Ubuntu |
| Ubuntu 24.04 ARM | Linux lab environment |
| Windows 11 ARM | Additional virtual lab environment |
| UTM | Virtual machine management |

## Lab Environment

- Host machine: MacBook Air M1
- Virtualisation: UTM
- Linux VM: Ubuntu 24.04 ARM
- Linux VM IP: `192.168.64.17`
- Packet analysis: Wireshark
- Scanning tool: Nmap 7.98

## Investigation 01 — DNS and QUIC Traffic Analysis

### Objective

To analyse normal browser-generated network traffic and understand DNS resolution, IPv6 communication, QUIC, and TLS-related activity.

### Activities Performed

- Captured browser-generated traffic using the Mac Wi-Fi interface (`en0`).
- Visited `example.com` and inspected DNS queries and responses.
- Examined an AAAA record and IPv6 address.
- Investigated QUIC traffic over UDP destination port 443.
- Identified Server Name Indication (SNI) information.
- Examined TLS 1.3 Client Hello information within the QUIC traffic.

### Key Observations

- DNS query for `example.com`.
- DNS response status: `NOERROR`.
- DNS transaction ID: `0x3894`.
- Observed IPv6 address: `2606:4700:9c65:72db:f2fd:491:ef6b:ff98`.
- Observed QUIC traffic involving `www.google.com`.
- Identified a QUIC Initial packet and TLS 1.3 Client Hello information.
- Client Hello fragment reassembled in frame 138.

### Finding

The investigation demonstrated normal DNS resolution and encrypted browser communication. The example.com DNS activity and Google-related QUIC traffic were separate observations.

No malicious activity was established from this capture.

## Investigation 02 — TCP SYN Port Scan Analysis

### Objective

To understand how a TCP SYN port scan appears in packet captures and identify its characteristics using Wireshark.

### Activities Performed

- Started an Ubuntu 24.04 ARM virtual machine.
- Identified the VM IP address as `192.168.64.17`.
- Performed a controlled Nmap SYN scan against the Ubuntu VM.
- Scanned TCP ports 1–1000.
- Captured packets using tcpdump.
- Analysed the packet capture in Wireshark.
- Applied display filters to isolate TCP SYN packets.

### Nmap Command

`sudo nmap -sS -p 1-1000 192.168.64.17`

### Wireshark Display Filter

`ip.src == 192.168.64.17 && ip.dst == 192.168.64.17 && tcp.flags.syn == 1 && tcp.flags.ack == 0`

### Key Observations

- Nmap reported the target host as up.
- All scanned ports were reported as filtered/no response.
- Scan duration was approximately 201.84 seconds.
- The packet capture contained approximately 2,000 SYN packets.
- Source and destination IP addresses were both `192.168.64.17`.
- An example packet used source port `36672` and destination port `25`.

### Finding

The investigation demonstrated how repeated TCP SYN packets targeting different destination ports can be identified during a controlled port scan.

The observed traffic was local to the Ubuntu VM because the scan targeted its own IP address. The results do not establish an external attack or prove that an external firewall blocked the scan.

## Skills Demonstrated

- Network traffic analysis
- Wireshark packet capture and filtering
- DNS investigation
- IPv6 traffic analysis
- QUIC protocol analysis
- TLS handshake inspection
- TCP/IP fundamentals
- Nmap port scanning
- TCP SYN scan identification
- Basic network security investigation

## Project Evidence

Screenshots from both investigations are available below.

### Investigation 01 — DNS and QUIC Analysis

![DNS AAAA Response](Screenshots/02-DNS-Response.png)

![QUIC Initial Packet](Screenshots/01-QUIC-Client-Hello-SNI.png)

![TLS 1.3 Client Hello](Screenshots/03-QUIC-TLS13-Client-Hello.png)

### Investigation 02 — TCP SYN Port Scan

![Nmap SYN Scan](Screenshots/01-TCP-SYN-Packets-Terminal.png)

![SYN Packet Count](Screenshots/02-TCP-SYN-Packet-Count.png)

![TCP SYN Flags Analysis](Screenshots/04-Wireshark-SYN-Scan-Packet-Analysis.png)

![TCP SYN Scan Traffic](Screenshots/05-TCP-SYN-Flag-Inspection.png)

### Investigation 01 — DNS and QUIC Analysis

![DNS and QUIC Analysis](Screenshots/DNS-Analysis.png)

### Investigation 02 — TCP SYN Port Scan Analysis

![TCP SYN Port Scan Analysis](Screenshots/SYN-Scan-Analysis.png)

## Limitations

- Investigations were performed in a controlled home lab.
- The DNS and QUIC capture contained normal browser-generated traffic.
- The SYN scan targeted the Ubuntu VM's own IP address.
- Encrypted application payloads were not decrypted.
- No real-world compromise or external attack was established.

## Conclusion

This project provided hands-on experience in analysing network traffic using Wireshark.

The investigations strengthened practical understanding of DNS resolution, IPv6, QUIC, TLS-related activity, TCP SYN scans, and packet filtering.

These skills are relevant to network monitoring, traffic investigation, and entry-level Security Operations Centre (SOC) Analyst responsibilities.