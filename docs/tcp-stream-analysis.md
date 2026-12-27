# TCP Stream Analysis Using Wireshark

## 1. Overview

TCP Stream analysis is used to follow and examine packets belonging to a specific TCP connection.

Wireshark provides the Follow TCP Stream feature to display the communication between a client and a server in a more organized view.

## 2. Analysis Environment

- Tool: Wireshark
- Protocol: TCP
- Display Filter: `tcp.stream eq 2`
- Stream Index: 2
- Total Packets Observed: 28

## 3. TCP Stream Observation

During the analysis, the selected TCP stream contained 28 packets belonging to one TCP connection.

The communication included TLS 1.3 traffic, such as:

- Client Hello
- Server Hello
- Application Data

These packets represent exchanges occurring within the selected TCP connection.

## 4. Understanding TCP Stream

TCP Stream helps analysts:

- Follow communication between client and server.
- Examine packet exchanges within one TCP connection.
- Understand the sequence of network communication.
- Investigate suspicious communication patterns.

A TCP stream is not the same as a single packet. One stream can contain multiple packets exchanged during a TCP connection.

## 5. Security Observation

TCP Stream analysis can help SOC analysts investigate unusual communication patterns, unexpected data exchanges, and connections to suspicious destinations.

When TLS encryption is used, application payload may remain unreadable without the appropriate decryption secrets.

## 6. Conclusion

This exercise demonstrates how Wireshark's Follow TCP Stream feature can simplify the analysis of TCP communication.

Understanding TCP streams is useful for network traffic investigation and Blue Team operations.
