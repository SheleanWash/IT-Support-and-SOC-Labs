# Lab 20 — Payroll Access Investigation and Analyst Handoff

## Case summary
I investigated whether the `alex` account read `payroll.csv` between a group membership change and a later approval entry. In the simulated evidence, `alex` signed in successfully, but its file read was denied. The successful read belonged to `sam`.

## Saved Splunk report
`Lab 20 - Payroll Authentication and File Access`

The report filters the simulated events to `alex` and returns two rows: the 14:06 sign-in and the 14:08 denied read. The timeline below includes the other case records.

## Evidence timeline — December 15, 2026

| Time | Source | Finding |
|---|---|---|
| 14:05 | Group change record | `helpdesk01` added `alex` to `Payroll-Readers`. The original request named `sam`. |
| 14:06 | Splunk report | `alex` signed in successfully. |
| 14:07 | DNS record | `LAB-PC` queried `payroll-review.example`, the hostname in the reported email. |
| 14:08 | File audit | The system denied the attempt by `alex` to read `payroll.csv`. |
| 14:09 | File audit | `sam` successfully read `payroll.csv`. |
| 14:12 | Ticket history | An amendment recorded approval for `alex` to join `Payroll-Readers`, seven minutes after the group change. |

## Handoff to the next analyst
- **Access approval:** Verify whether an authorized approver approved `alex` for `Payroll-Readers` by 14:05. Check the ticket history and any approval channel recognized by policy. Escalate the discrepancy if prior approval remains unverified.
- **Reported email:** The DNS record identifies the device that looked up the hostname. To determine whether Alex clicked the link, check for a user-click event tied to Alex, the original message, and its URL.
