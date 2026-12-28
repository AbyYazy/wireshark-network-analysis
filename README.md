# Network Traffic Analysis Using Wireshark

## Project Overview

This project focuses on network traffic analysis using Wireshark to understand network communication, identify protocol behavior, and examine packet-level information.

The analysis covers several network protocols, including DNS, TCP, UDP, QUIC, and ARP.

This project is part of my cybersecurity learning journey and portfolio development, with a focus on Blue Team and Security Operations Center (SOC) fundamentals.

## Project Objectives

- Understand network communication through packet analysis.
- Analyze DNS queries and responses.
- Understand TCP Three-Way Handshake.
- Examine TCP communication using TCP Stream.
- Identify UDP traffic characteristics.
- Understand QUIC communication over UDP.
- Analyze ARP requests and replies.
- Recognize normal network communication patterns.

## Tools Used

- Wireshark
- Windows
- Network Packet Capture (PCAP/PCAPNG)

## Analysis Scope

| Protocol | Analysis |
|---|---|
| DNS | Domain name resolution and DNS responses |
| TCP | Three-Way Handshake and TCP Stream |
| UDP | UDP packet characteristics |
| QUIC | QUIC Initial and Handshake packets |
| ARP | IP address to MAC address resolution |

## Key Findings

### 1. DNS Analysis
Observed DNS queries and responses, including domain resolution through CNAME and A records.

### 2. TCP Analysis
Identified TCP Three-Way Handshake (SYN, SYN-ACK, ACK) and examined packets belonging to a TCP connection using TCP Stream.

### 3. UDP Analysis
Examined UDP communication and identified its connectionless characteristics.

### 4. QUIC Analysis
Observed QUIC Version 1 traffic, including Initial and Handshake packet types. Learned that QUIC operates over UDP and uses TLS 1.3 for security.

### 5. ARP Analysis
Examined ARP Request and ARP Reply packets to understand how devices resolve IPv4 addresses into MAC addresses on a local network.

## Repository Structure

```text
wireshark-network-analysis/
├── README.md
├── captures/
├── docs/
├── reports/
└── screenshots/
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Reading and interpreting network packets.
- Understanding common network protocols.
- Using Wireshark display filters.
- Analyzing communication patterns.
- Developing foundational network security analysis skills.

## Disclaimer

This project was conducted for educational purposes in a controlled environment. The analysis does not establish that any observed traffic is malicious without further investigation.

## Project Screenshots

### 1. DNS Analysis
![DNS Analysis](screenshots/dns-analysis-answer.png)

### 2. TCP Three-Way Handshake
![TCP SYN Analysis](screenshots/tcp-syn-analysis.png)

### 3. TCP Stream Analysis
![TCP Stream Analysis](screenshots/tcp-stream-analysis.png)

### 4. UDP Traffic Analysis
![UDP Analysis](screenshots/udp-traffic-analysis.png)

### 5. QUIC Handshake Analysis
![QUIC Analysis](screenshots/quic-handshake-analysis.png)

### 6. ARP Request Analysis
![ARP Request](screenshots/arp-request-analysis.png)

### 7. ARP Reply Analysis
![ARP Reply](screenshots/arp-reply-analysis.png)
