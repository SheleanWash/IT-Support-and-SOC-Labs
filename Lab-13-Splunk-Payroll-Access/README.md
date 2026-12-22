# Lab 13 — Investigating a Payroll Access Change in Splunk

## Question
Which account received payroll access, and who made the change?

## Evidence
At 14:05, the Splunk event showed:
- Changed by: `helpdesk01`
- Account added: `alex`
- Access group: `Payroll-Readers`

## Finding
The `helpdesk01` account added `alex` to `Payroll-Readers`.
To verify approval, I would compare the account and group with the access request.
