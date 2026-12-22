# Lab 18 — Investigating a Reported Payroll Link

## Evidence
A reported email titled “Payroll access updated” contained the hostname
`payroll-review.example`. At 14:07, a simulated Wireshark record showed
`LAB-PC` issuing a DNS query for that hostname.

## Analyst finding
I confirmed that `LAB-PC` looked up the hostname. Whether Alex clicked
the link in the reported email remains unverified.

## Next step
I would check which account was signed in to `LAB-PC` at 14:07 and look
for the exact URL in that session’s browser history or proxy logs. I would
also check the email security logs for a user-click event tied to Alex,
the URL, and the reported message.
