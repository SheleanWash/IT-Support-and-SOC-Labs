# Lab 17 — Identify a Successful File Read with PowerShell

## Objective
Identify which account successfully read `payroll.csv` in a simulated Windows file-audit sample.

## PowerShell
```powershell
$audit = '14:08,alex,payroll.csv,Read,Denied', '14:09,sam,payroll.csv,Read,Success'
$audit | Select-String ',Read,Success$'
```

## Result
```text
14:09,sam,payroll.csv,Read,Success
```

## Analyst finding
The sample contained two attempts to read the same file. The `alex` account was denied at 14:08. One minute later, the `sam` account successfully read `payroll.csv`.
