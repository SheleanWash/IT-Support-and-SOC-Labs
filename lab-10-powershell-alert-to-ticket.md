# Lab 10 – Turning a Login Alert into a Draft Ticket

I used PowerShell to turn a mock login alert into a draft ticket when the failed-login count reached three.

## Workflow

```powershell
$alert = [pscustomobject]@{
    User         = 'Alex'
    FailedLogins = 3
    Device       = 'LAB-PC'
}

$ticket = if ($alert.FailedLogins -ge 3) {
    [pscustomobject]@{
        Status  = 'Draft'
        Summary = "$($alert.User) had $($alert.FailedLogins) failed logins on $($alert.Device)."
    }
}

$ticket
```

## Result

The threshold check returned `True`. The draft ticket identified Alex, the three failed logins, and the affected device, `LAB-PC`.

This test confirmed that an alert exactly at the threshold produces a draft. An analyst would still need to review the sign-in activity to determine why the attempts failed.
