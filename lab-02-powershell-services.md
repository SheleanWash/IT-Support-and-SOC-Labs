# Lab 02 – Checking the Windows Print Spooler with PowerShell

I used PowerShell to answer two questions about the Print Spooler on my laptop.

| What I checked | Command | Result |
|---|---|---|
| Is the service running now? | `Get-Service -Name Spooler` | Running |
| How is it set to start? | `(Get-Service -Name Spooler).StartType` | Automatic |

I confirmed the service was running when I checked and that Windows was set to start it automatically.
