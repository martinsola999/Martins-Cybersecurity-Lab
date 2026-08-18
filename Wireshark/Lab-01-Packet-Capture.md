# Lab 01 - Wireshark Packet Capture & TCP Analysis

## Objective

The objective of this lab was to capture network traffic using Wireshark and learn how to identify IP addresses, TCP ports, TCP flags, HTTPS traffic, and the TCP three-way handshake.

## Lab Environment

- Operating System: Kali Linux
- Network Interface: eth0
- Packet Analyzer: Wireshark
- Kali IP Address: 192.168.33.4

## Wireshark Filters Used

### HTTP Traffic
http

### DNS Traffic
dns

### TCP Traffic
tcp

### HTTPS / Port 443
tcp.port == 443

### TCP SYN Packets
tcp.flags.syn == 1

## Packet Analysis

During the capture, I identified TCP communication between my Kali Linux system and remote servers.

One HTTPS connection used:

- Source IP: 192.168.33.4
- Destination IP: 216.24.57.1
- Source Port: 35068
- Destination Port: 443
- Protocol: TCP

## TCP Three-Way Handshake

I captured the TCP three-way handshake:

1. 192.168.33.4 -> 216.24.57.1 : SYN
2. 216.24.57.1 -> 192.168.33.4 : SYN, ACK
3. 192.168.33.4 -> 216.24.57.1 : ACK

This establishes a TCP connection between the client and server.

## TLS / HTTPS

After the TCP connection was established, Wireshark showed TLSv1.3 traffic, including Client Hello, Server Hello, and encrypted application data.

This demonstrated that HTTPS traffic uses TLS to protect the contents of communication.

## What I Learned

From this lab I learned how to:

- Capture packets using Wireshark
- Use Wireshark display filters
- Identify source and destination IP addresses
- Identify TCP source and destination ports
- Recognize TCP flags such as SYN, ACK, PSH, and RST
- Identify the TCP three-way handshake
- Recognize HTTPS traffic on TCP port 443
- Identify TLS traffic

## Conclusion

This lab helped me understand how devices establish TCP connections and how Wireshark can be used to analyze network communication.

All traffic analyzed in this lab was captured from my own lab environment for educational cybersecurity practice.
