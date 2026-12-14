# Lab 07 – Verifying a TCP Handshake with Wireshark

## What I tested

In Lab 3, PowerShell showed that my laptop could connect to example.com on port 443. In this lab, I captured the packets on my Wi-Fi 2 adapter to see how that connection was established.

## How I found the connection

I started a Wireshark capture and ran `Test-NetConnection example.com -Port 443` in PowerShell. The test returned `RemoteAddress: 172.66.147.243` and `TcpTestSucceeded: True`.

I stopped the capture and applied this display filter:

`ip.addr == 172.66.147.243 && tcp.port == 443`

## What I observed

| Step | Direction | TCP flags |
|---|---|---|
| 1 | Laptop port 61228 → server port 443 | SYN |
| 2 | Server port 443 → laptop port 61228 | SYN, ACK |
| 3 | Laptop port 61228 → server port 443 | ACK |

## Finding

I confirmed that my laptop and the server completed the TCP handshake. Following the same pair of ports in both directions helped me identify which packets belonged to this connection.
