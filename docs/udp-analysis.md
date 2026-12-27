# UDP Traffic Analysis Using Wireshark

## 1. Overview

This analysis focuses on observing UDP (User Datagram Protocol) communication using Wireshark.

UDP is a connectionless transport-layer protocol. Unlike TCP, UDP does not require a Three-Way Handshake before transmitting data.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: UDP
- Destination Port: 443
- Display Filter: `udp`

## 3. Packet Analysis

The captured UDP packet showed the following information:

| Field | Observed Value |
|---|---|
| Source IP | 192.168.100.38 |
| Destination IP | 142.251.153.119 |
| Source Port | 49720 |
| Destination Port | 443 |
| UDP Length | 37 bytes |
| Payload Length | 29 bytes |

## 4. UDP Characteristics

The observed packet demonstrates several UDP characteristics:

- UDP is connectionless.
- UDP does not use a TCP Three-Way Handshake.
- UDP has a relatively simple header.
- UDP does not guarantee packet delivery, ordering, or retransmission at the transport layer.

## 5. Port 443 Observation

The captured packet used destination port 443.

Port 443 is commonly associated with HTTPS traffic. UDP traffic on this port can also be used by QUIC.

However, the destination port alone is not sufficient to identify the application protocol as QUIC. Additional packet analysis is required.

## 6. Key Findings

- UDP communication was observed between two IP addresses.
- The destination port was 443.
- The total UDP length was 37 bytes.
- The UDP payload length was 29 bytes.
- No TCP Three-Way Handshake was involved in this UDP packet exchange.

## 7. Security Observation

UDP traffic analysis can help security analysts investigate unusual traffic volumes, unexpected destination ports, repeated requests, and suspicious communication patterns.

A UDP packet is not automatically malicious simply because it does not establish a TCP connection.

Additional context and traffic analysis are required to determine whether communication is normal or suspicious.

## 8. Conclusion

This exercise demonstrates how Wireshark can be used to inspect UDP packet fields and understand the characteristics of connectionless communication.

Understanding UDP is important for network monitoring, traffic analysis, and Blue Team operations.
