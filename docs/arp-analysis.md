# ARP Traffic Analysis Using Wireshark

## 1. Overview

This analysis focuses on observing ARP (Address Resolution Protocol) communication using Wireshark.

ARP is used to resolve an IPv4 address into a corresponding MAC address within a local network.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: ARP
- Display Filter: `arp`
- Capture Method: Network packet capture while communicating with the local gateway.

## 3. ARP Request Analysis

The captured ARP Request packet showed the following information:

| Field | Observed Value |
|---|---|
| Packet Number | 139 |
| Opcode | Request (1) |
| Sender IP | 192.168.1.1 |
| Target IP | 192.168.1.9 |
| Target MAC | 00:00:00:00:00:00 |
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |

The request contains the question:

`Who has 192.168.1.9? Tell 192.168.1.1`

This means the sender is asking which device owns the IPv4 address 192.168.1.9.

The target MAC address is filled with zeros because the sender does not yet know the destination MAC address.

## 4. ARP Reply Analysis

The captured ARP Reply packet showed the following information:

| Field | Observed Value |
|---|---|
| Packet Number | 140 |
| Opcode | Reply (2) |
| Sender IP | 192.168.1.9 |
| Sender MAC | 00:45:e2:xx:xx:xx |
| Target IP | 192.168.1.1 |
| Target MAC | c8:d2:88:xx:xx:xx |

The reply contains the information:

`192.168.1.9 is at [MAC Address]`

This response provides the MAC address associated with the requested IPv4 address.

MAC addresses are partially masked in this public documentation for privacy.

## 5. ARP Communication Process

The observed communication follows this process:

1. A device sends an ARP Request to discover a MAC address.
2. The request asks which device owns a specific IPv4 address.
3. The device with the matching IP address responds with an ARP Reply.
4. The sender can then use the resolved MAC address for local network communication.

## 6. Key Findings

- ARP Request and ARP Reply packets were successfully captured.
- The request used Opcode 1.
- The reply used Opcode 2.
- ARP was used to resolve an IPv4 address into a MAC address.
- The communication occurred within a local network.

## 7. Security Observation

ARP analysis can help security analysts investigate unusual IP-to-MAC address mappings, unexpected ARP announcements, and potential ARP spoofing activity.

However, a normal ARP Request or Reply does not automatically indicate malicious activity. Additional evidence and network context are required.

## 8. Conclusion

This exercise demonstrates how Wireshark can be used to inspect ARP communication and understand how devices discover MAC addresses within a local network.

Understanding ARP behavior is useful for network troubleshooting, traffic monitoring, and Blue Team security analysis.
