# Lab 12 — Investigating a Suspicious Sign-In with Splunk

## Objective

I used Splunk to build a timeline for a simulated account-access alert. My goal was to decide which event to escalate after Alex reported receiving a password-reset email she hadn’t requested.

## Splunk search

This search generates three practice records. The times are part of the simulated data.

```spl
| makeresults
| eval event=split("09:02 | Reset email received;09:06 | Sign-in failed;09:08 | Sign-in succeeded",";")
| mvexpand event
| eval account="alex"
| table account event
```

## Timeline

| Time | Account | Event |
|---|---|---|
| 09:02 | alex | Password-reset email received |
| 09:06 | alex | Sign-in failed |
| 09:08 | alex | Sign-in succeeded |

## Investigation

The successful sign-in occurred two minutes after the failed attempt. Both records named the same account. To check whether the attempts came from the same computer, I would compare the device IDs in the original sign-in logs. The practice records contained only the account and event.

To verify the activity, I would call Alex using the number in the company directory and ask, “How many times did you try to sign in this morning, and around what time?” In the exercise, Alex said she hadn’t signed in that morning.

## Analyst handoff

I would escalate the **09:08 successful sign-in** as possible unauthorized access because Alex said she hadn’t signed in. I would include the 09:06 failure and the unexpected reset email as context. My next step would be to review the device ID, source IP, and authentication method for the successful sign-in. Whether the email played a role remains an open question.
