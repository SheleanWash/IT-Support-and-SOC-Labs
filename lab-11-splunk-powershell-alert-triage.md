# Lab 11 — Splunk PowerShell Alert Triage

## Objective

I investigated two simulated PowerShell alerts on `LAB-PC`. My goal was to identify which alert matched an approved change and explain which one I would escalate.

## Splunk search

I ran this search in Splunk to generate the two practice alerts. The change ticket, user report, and firewall record were separate pieces of evidence supplied by the lab.

```spl
| makeresults count=2
| streamstats count as alert
| eval time=if(alert=1,"09:12","09:14"), host="LAB-PC"
| eval parent=if(alert=1,"services.exe","WINWORD.EXE"), process="powershell.exe"
| eval account=if(alert=1,"svc_inventory","alex")
| table alert time host account parent process
```

## Results

| Alert | Time | Host | Account | Parent process | Child process |
|---|---|---|---|---|---|
| 1 | 09:12 | LAB-PC | svc_inventory | services.exe | powershell.exe |
| 2 | 09:14 | LAB-PC | alex | WINWORD.EXE | powershell.exe |

## Findings

- **Alert 1 matched the change ticket.** Ticket `CHG-42` approved an inventory run on `LAB-PC` under `svc_inventory` from 09:10 to 09:20. Alert 1 matched the host, account, and time window.
- **Alert 2 warranted escalation.** At 09:13, Alex reported opening `Invoice.docm`. One minute later, Microsoft Word launched PowerShell under Alex’s account. Both alerts fell within the maintenance window, but the ticket authorized only `svc_inventory` for the inventory run.
- **The network connection needed verification.** At 09:14, the firewall allowed an outbound connection from `LAB-PC` to `192.0.2.44:443`. The firewall record identified the host and destination. Which process made the connection remained an open question.

## Analyst handoff

I would escalate Alert 2 for investigation. Word launched PowerShell under Alex’s account one minute after Alex reported opening the document. My next step would be to check endpoint detection and response (EDR) network records or Sysmon Event ID 3, if available, to identify which process connected to `192.0.2.44:443` at 09:14.
