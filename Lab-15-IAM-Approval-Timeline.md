# Lab 15 — IAM Approval Timeline & Change-Management Audit

## Scenario
In Lab 14, the approved request named `sam`, but the Splunk event showed that `helpdesk01` added `alex` to `Payroll-Readers`. In this follow-up exercise, I used a simulated ticket amendment to check whether approval for `alex` was on record when access was granted.

## Tools and skills
- Splunk — interpreting a group membership change
- PowerShell — comparing timestamps with `[datetime]` and `.TotalMinutes`
- IAM auditing — checking the account, group, approver, and timing of an access change

## Evidence

| Time on December 15, 2026 | Source | Event |
|---|---|---|
| 14:05 | Splunk lab event | `helpdesk01` added `alex` to `Payroll-Readers`. |
| 14:12 | Simulated ticket amendment | Approval for `alex` to join `Payroll-Readers` was recorded. |

## PowerShell verification

```powershell
$accessAddedAt = [datetime]'2026-12-15T14:05:00'
$approvalRecordedAt = [datetime]'2026-12-15T14:12:00'
($approvalRecordedAt - $accessAddedAt).TotalMinutes
```

**Result:** `7`

## Analyst finding
Access was granted seven minutes before approval was recorded in the amendment. Prior authorization remains unverified.

## Next step
I would review the ITSM ticket’s audit history and any timestamped email or Teams/Slack messages for evidence that an authorized approver approved `alex` for `Payroll-Readers` by 14:05. I would check whether the approval method met policy and escalate the discrepancy for access review if I could not verify prior authorization.
