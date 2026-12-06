# IT Support and SOC Labs

Five offline practice investigations using synthetic records. Each case includes the evidence, the query, the expected output and an analyst handoff. To reproduce any case, save its input as sample.csv and its query as analysis.sql, then use the Python runner at the end.

## Apache access log review

Which requested paths returned client or server errors?

**Input · sample.csv**

```csv
time,method,path,status
11:01,GET,/home,200
11:02,GET,/old-help,404
11:03,GET,/old-help,404
11:04,POST,/support,503
11:05,GET,/home,200
```

**Analysis · analysis.sql**

```sql
SELECT path, status, COUNT(*) AS responses
FROM events WHERE CAST(status AS INTEGER) BETWEEN 400 AND 599
GROUP BY path, status ORDER BY responses DESC, path;
```

**Expected output**

```csv
path,status,responses
/old-help,404,2
/support,503,1
```

The retired help path returned two 404s. The support endpoint returned one 503. Check the help link target and correlate the 503 with application logs. The sample is a normalized access-log extract.

## Authentication threshold review

Which account meets a review threshold of three failed sign-ins during the sample window?

**Input · sample.csv**

```csv
time,account,outcome
10:00,Alex,failure
10:01,Jordan,failure
10:02,Alex,failure
10:03,Alex,failure
10:04,Alex,success
```

**Analysis · analysis.sql**

```sql
SELECT account, COUNT(*) AS failures
FROM events
WHERE outcome = 'failure'
GROUP BY account HAVING COUNT(*) >= 3
ORDER BY failures DESC, account;
```

**Expected output**

```csv
account,failures
Alex,3
```

Alex meets the threshold. A later success merits context: verify the account owner and source before interpreting the sequence. This synthetic replay builds on the November Splunk exercise.

**Equivalent Splunk search**

```spl
index=lab_auth outcome="failure"
| stats count AS failures by account
| where failures >= 3
| sort - failures account
```

## DNS troubleshooting

Which client repeatedly requested a name that did not resolve?

**Input · sample.csv**

```csv
time,client,domain,rcode
12:00,workstation-a,portal.example.test,NOERROR
12:01,workstation-b,poratl.example.test,NXDOMAIN
12:02,workstation-b,poratl.example.test,NXDOMAIN
12:03,workstation-b,portal.example.test,NOERROR
```

**Analysis · analysis.sql**

```sql
SELECT client, domain, COUNT(*) AS name_errors
FROM events WHERE rcode = 'NXDOMAIN'
GROUP BY client, domain ORDER BY name_errors DESC, client, domain;
```

**Expected output**

```csv
client,domain,name_errors
workstation-b,poratl.example.test,2
```

A misspelling is plausible because the same client later resolved portal.example.test. Confirm the configured hostname with the user before changing DNS settings.

## Help desk queue triage

Which open tickets need the next analyst’s attention first?

**Input · sample.csv**

```csv
ticket,priority,state,age_hours,symptom
INC101,P2,Open,5,Shared printer unavailable
INC102,P1,Open,2,Campus sign-in unavailable
INC103,P1,Resolved,9,VPN interruption
INC104,P2,Open,7,Department share inaccessible
```

**Analysis · analysis.sql**

```sql
SELECT ticket, priority, age_hours, symptom FROM events
WHERE state = 'Open'
ORDER BY priority, CAST(age_hours AS INTEGER) DESC, ticket;
```

**Expected output**

```csv
ticket,priority,age_hours,symptom
INC102,P1,2,Campus sign-in unavailable
INC104,P2,7,Department share inaccessible
INC101,P2,5,Shared printer unavailable
```

Handle INC102 first under this exercise’s priority policy. For the two P2 tickets, start with the older INC104. Handoff: confirm affected users, record the last successful access, and route to the share owner if permissions need review.

## Windows event triage

Which services generated repeated unexpected-stop events during this sample?

**Input · sample.csv**

```csv
time,provider,event_id,service
09:10,Service Control Manager,7031,Print Spooler
09:12,Service Control Manager,7031,Print Spooler
09:14,Service Control Manager,7036,Print Spooler
09:18,Service Control Manager,7031,Example Service
```

**Analysis · analysis.sql**

```sql
SELECT service, COUNT(*) AS stops, MIN(time) AS first_seen, MAX(time) AS last_seen
FROM events
WHERE provider = 'Service Control Manager' AND event_id = '7031'
GROUP BY service
ORDER BY stops DESC, service;
```

**Expected output**

```csv
service,stops,first_seen,last_seen
Print Spooler,2,09:10,09:12
Example Service,1,09:18,09:18
```

The spooler has two unexpected stops in two minutes. Ticket note: Check nearby Application log entries and ask whether printing failed during that window. The later state-change event alone does not confirm recovery.

## Reproduce a case

Save the following as run.py alongside sample.csv and analysis.sql. Run `python run.py` with Python 3. Compare the output with the case above.

```python
import csv
import sqlite3
from pathlib import Path

with open("sample.csv", newline="") as source:
    records = csv.reader(source)
    fields = next(records)
    assert all(field.isidentifier() for field in fields)
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE events (" + ", ".join(fields) + ")")
    slots = ", ".join("?" for field in fields)
    db.executemany(f"INSERT INTO events VALUES ({slots})", records)
for row in db.execute(Path("analysis.sql").read_text()):
    print(*row, sep=", ")
```
