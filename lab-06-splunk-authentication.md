# Lab 06 – Investigating Login Activity in Splunk

I investigated how Splunk recorded successful logins. I found two login event formats that stored the outcome in different fields and used different labels for success.

## Search

```spl
index=_audit action=*login*
| eval outcome=coalesce(result, info)
| eval outcome=if(outcome IN ("success","succeeded"),"success",outcome)
| stats count by outcome
```

`coalesce(result, info)` takes the first field with a value. I then grouped `success` and `succeeded` under one label so I could count them together.

## Findings

| Date checked | Successful log records |
|---|---:|
| October 15, 2026 | 4 |
| October 19, 2026 | 6 |

These were two separate search runs. Both event formats can describe the same login, so the counts alone cannot tell me how many distinct sessions occurred.

## Troubleshooting

When I typed `results` instead of `result`, some records had no outcome and dropped out of the grouped count. Checking the field name against the original events helped me catch the mistake.

## Report and dashboard

I saved the report as **Splunk Login Outcome Summary** and added the **Login Outcome Summary** panel to my **PJP SOC Lab — Authentication Monitoring** dashboard.
