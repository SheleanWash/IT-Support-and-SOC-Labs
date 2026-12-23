# Lab 19 — IAM Access Evidence Review

## Claim reviewed
“Alex was approved to read payroll.csv at 14:05 and successfully opened it.”

## Findings from the simulated records

1. **Group membership:** At 14:05, `helpdesk01` added `alex` to `Payroll-Readers`.
2. **File access:** At 14:08, the file audit recorded a denied attempt by `alex` to read `payroll.csv`.
3. **Approval timing:** The original request named `sam`. At 14:12, a ticket amendment recorded approval for `alex` to join `Payroll-Readers`. Whether anyone had authorized the 14:05 addition remains unverified.

## Analyst conclusion
The file audit contradicts the claim that Alex’s 14:08 read succeeded. To verify prior authorization for the group change, I would check the ticket history for an authorized approver’s timestamped decision covering `alex` and `Payroll-Readers` by 14:05.
