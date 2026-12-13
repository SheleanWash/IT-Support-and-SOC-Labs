# Lab 05 – Checking Windows Firewall with PowerShell

I checked which firewall profile my Wi-Fi connection was using and whether that profile was enabled.

## What I checked

1. I ran `Get-NetFirewallProfile | Select-Object Name, Enabled`. Domain, Private, and Public each showed `True`.
2. I ran `Get-NetConnectionProfile -InterfaceAlias 'Wi-Fi 2' | Select-Object -ExpandProperty NetworkCategory`. The result was `Public`.

## Finding

At the time of the check, Wi-Fi 2 was using the Public network profile, and Windows Firewall was enabled for it. Both commands only read the settings.
