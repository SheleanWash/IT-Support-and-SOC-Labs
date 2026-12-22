# Lab 16 — Splunk Payroll Access Review

## Investigation question
What did the `alex` account do between the payroll group change at 14:05 and the recorded approval at 14:12?

## Splunk search
I created three simulated events and filtered for `alex` to check the sign-in and file-read results for that account.

```spl
| makeresults
| eval record=split("14:06,alex,sign-in,success;14:08,alex,payroll.csv read,denied;14:09,sam,payroll.csv read,success",";")
| mvexpand record
| eval parts=split(record,",")
| eval time=mvindex(parts,0), account=mvindex(parts,1), action=mvindex(parts,2), result=mvindex(parts,3)
| where account="alex"
| table time account action result
```

## Results

| Time | Account | Action | Result |
|---|---|---|---|
| 14:06 | alex | Sign in | Success |
| 14:08 | alex | Read payroll.csv | Denied |

## Analyst finding
The `alex` account signed in successfully at 14:06. Two minutes later, its attempt to read `payroll.csv` was denied. The first event confirmed successful authentication. The second showed that the file access control blocked this specific read attempt.
