# Lab 03 – Checking Network Connectivity with PowerShell

I used PowerShell to check whether my laptop’s Wi-Fi adapter was up and whether my laptop could connect to an external server.

## 1. Check the network adapter

`Get-NetAdapter | Select-Object Name, Status`

The adapter named `Wi-Fi 2` showed `Up`.

## 2. Test the connection

`Test-NetConnection example.com -Port 443`

PowerShell returned `TcpTestSucceeded: True`. This confirmed my laptop could make a TCP connection to `example.com` on port 443 at the time of the test.
