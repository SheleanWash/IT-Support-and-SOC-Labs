# Lab 08 – Endpoint Alert Triage

## Scenario
In this simulated SOC exercise, I reviewed an alert from a finance laptop after a user opened an emailed invoice.

## Evidence
1. Word launched PowerShell. The command showed an attempt to download a file from an unfamiliar website.
2. A file creation record showed that PowerShell saved `invoice_update.exe` in the user’s Downloads folder.
3. A process creation record showed that `invoice_update.exe` started.

## Decision and handoff
I would escalate this alert for immediate investigation. An emailed invoice led to an unexpected download, and the endpoint records showed the executable ran. Its behavior after launch and its impact on the laptop remain unknown.

I would ask the incident response team to review the executable’s child processes and network connections and assess whether to isolate the laptop.
