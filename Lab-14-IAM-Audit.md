# Lab 14 — IAM Audit: Payroll Group Membership

## Objective
Check whether the account added to `Payroll-Readers` matched the account named in the approved practice request.

## Evidence

| Source | What I found |
|---|---|
| Approved access request | `sam` was approved for `Payroll-Readers`. |
| Splunk event from Lab 13 | At 14:05, `helpdesk01` added `alex` to `Payroll-Readers`. |

## PowerShell check
I compared the account named in the request with the account recorded in Splunk.

```powershell
$approvedAccount = 'sam'
$accountAdded = 'alex'
$approvedAccount -eq $accountAdded
```

**Result:** `False`

## Analyst finding
The request approved `sam`, but `alex` received the group membership. I confirmed the mismatch. Whether `alex` had separate approval remains open.

## Next step
I would check the ticket history for an amendment or separate approval covering `alex` at 14:05. If I found no matching approval, I would escalate the discrepancy for access review.
