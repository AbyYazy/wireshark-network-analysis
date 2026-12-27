# DNS Traffic Analysis Using Wireshark

## 1. Overview

This analysis focuses on observing DNS (Domain Name System) communication using Wireshark.

DNS is used to translate domain names into IP addresses so that devices can communicate with servers over a network.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: DNS over UDP
- Destination Port: 53
- Display Filter: `dns`

## 3. Packet Analysis

The captured DNS traffic showed the following information:

| Field | Observed Value |
|---|---|
| Source IP | 192.168.100.38 |
| Destination IP | 192.168.100.1 |
| Protocol | DNS over UDP |
| Destination Port | 53 |
| Query | i.clarity.ms |
| Response Code | No error |
| Answer Records | 2 |

## 4. DNS Response Analysis

The DNS response contained two records:

- CNAME Record: `vms-clarity-ingest-eus2-c.eastus2.cloudapp.azure.com`
- A Record: `4.153.72.49`

The CNAME record points the queried domain to another domain name, while the A record provides the corresponding IPv4 address.

The response code `No error` indicates that the DNS query was successfully processed.

## 5. Key Findings

- DNS communication was observed over UDP.
- The destination port was 53.
- The DNS response contained CNAME and A records.
- The DNS resolution completed without an error.

## 6. Security Observation

DNS traffic analysis can help security analysts investigate unusual domain requests, suspicious DNS patterns, and potentially malicious domain resolution.

However, a successful DNS response alone does not indicate whether a domain is safe or malicious. Additional investigation is required.

## 7. Conclusion

This analysis demonstrates how Wireshark can be used to inspect DNS queries and responses, understand domain resolution, and identify important DNS packet fields.

The exercise provides a foundation for network traffic analysis in Blue Team and SOC operations.
