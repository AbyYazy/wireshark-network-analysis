# TCP Traffic Analysis Using Wireshark

## 1. Overview

This analysis focuses on understanding TCP (Transmission Control Protocol) communication using Wireshark.

TCP is a connection-oriented protocol that establishes a reliable connection between two devices before transmitting application data.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: TCP
- Destination Port: 443
- Display Filter: `tcp`
- Stream Filter: `tcp.stream eq 2`

## 3. TCP Three-Way Handshake

The captured traffic showed the TCP Three-Way Handshake process:

| Step | Packet | Description |
|---|---|---|
| 1 | SYN | Client requests to establish a connection |
| 2 | SYN-ACK | Server acknowledges the request |
| 3 | ACK | Client confirms the connection |

Observed packet details:

| Field | Value |
|---|---|
| Client IP | 192.168.100.38 |
| Server IP | 4.153.72.49 |
| Source Port | 49927 |
| Destination Port | 443 |

## 4. TCP Stream Analysis

The display filter `tcp.stream eq 2` was used to examine packets belonging to one TCP connection.

The selected stream contained 28 packets.

The stream also showed TLS 1.3 traffic, including:

- Client Hello
- Server Hello
- Application Data

TCP Stream helps analysts follow packet exchanges within a specific TCP connection.

## 5. Key Findings

- TCP communication used destination port 443.
- The Three-Way Handshake was observed.
- The connection consisted of 28 packets in the selected stream.
- TLS 1.3 traffic was observed within the connection.

## 6. Security Observation

TCP analysis can help identify unusual connection attempts, repeated connection failures, unexpected ports, and suspicious communication patterns.

The presence of HTTPS or TLS traffic does not automatically establish that the communication is safe. Further investigation may be necessary.

## 7. Conclusion

This exercise demonstrates how Wireshark can be used to analyze TCP connection establishment and inspect packet exchanges through TCP Stream.

Understanding TCP behavior is an important foundation for network monitoring and SOC operations.
