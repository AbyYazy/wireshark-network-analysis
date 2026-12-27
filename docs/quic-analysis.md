# QUIC Traffic Analysis Using Wireshark

## 1. Overview

This analysis focuses on observing QUIC (Quick UDP Internet Connections) traffic using Wireshark.

QUIC is a modern transport protocol that operates over UDP. It provides secure communication and supports TLS 1.3 integration.

QUIC is also used by HTTP/3 to improve web communication performance.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: QUIC
- QUIC Version: 1
- Transport Protocol: UDP
- Display Filter: `quic`

## 3. QUIC Initial Packet Analysis

The captured packet showed the following information:

| Field | Observed Value |
|---|---|
| Source IP | 192.168.100.38 |
| Destination IP | 160.79.104.10 |
| QUIC Version | 1 |
| Header Type | Long Header |
| Packet Type | Initial |
| Destination Connection ID Length | 8 bytes |
| Token Length | 0 bytes |

The Initial packet is part of the QUIC connection establishment process.

## 4. QUIC Handshake Packet Analysis

Another captured packet showed the following information:

| Field | Observed Value |
|---|---|
| Source IP | 192.168.100.38 |
| Destination IP | 160.79.104.10 |
| QUIC Version | 1 |
| Header Type | Long Header |
| Packet Type | Handshake |
| Destination Connection ID Length | 20 bytes |
| Source Connection ID Length | 0 bytes |
| Packet Length | 1292 bytes |

The Handshake packet is involved in establishing the secure QUIC connection.

## 5. TLS 1.3 and Decryption Observation

QUIC integrates TLS 1.3 to provide encryption and secure communication.

During the analysis, Wireshark displayed the warning:

`Failed to create decryption context: Secrets are not available`

This indicates that the required secrets for decrypting the traffic were unavailable to Wireshark.

This warning does not by itself indicate that the QUIC connection failed.

## 6. Key Findings

- QUIC Version 1 traffic was observed.
- QUIC Initial and Handshake packet types were identified.
- QUIC communication operated over UDP.
- TLS 1.3 is integrated into QUIC security.
- Wireshark could not decrypt the traffic because the required secrets were unavailable.

## 7. Security Observation

QUIC traffic analysis can help security analysts understand modern encrypted network communication.

Analysts can inspect visible packet metadata, connection behavior, and traffic patterns even when application data cannot be decrypted.

Encrypted traffic alone should not be considered malicious.

## 8. Conclusion

This exercise demonstrates how Wireshark can identify QUIC Version 1 packets and distinguish Initial and Handshake packet types.

Understanding QUIC is useful for modern network traffic analysis, particularly when investigating HTTP/3 communication and encrypted traffic in Blue Team operations.
