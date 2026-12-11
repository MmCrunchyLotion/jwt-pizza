# Incident: YYYY-MM-DD HH-mm-ss

## Summary

```md
Between the hour of 03:15 UTC and 03:35 UTC on 2026/12/11, 1 user encountered pizza creation failures. The event was triggered by a Chaos Monkey test initiated at 21:00 UTC on 2026/12/07. The Chaos Monkey test contained a section of code that disabled the jwt-pizza factory order fulfilment process.

This code caused pizza creation requests made on pizza.dp453.click to fail. After internal testing code was switched off, and traffic was simulated, the event was detected by a spike in the pizza creation failure rate. The team started working on the event by examining logs and checking related metrics. This severity level 2 incident affected 100% of users.
```

## Detection

```md
This incident was detected when the Pizza Creation failure alert was triggered and Dane Peterson was emailed.

The initial Chaos trigger was missed for 2 reasons:

1.  The flag set to check if alerts would trigger was left on, blocking the true chaos bug from affecting the metrics
2.  There was no traffic being driven to pizza.dp543.click on the day the chaos trigger began

Changes that have already been made:

1.  Testing flag switched to false
2.  Traffic simulation was modified to simulate user traffic more accurately

Changes that will be made:

1.  Modifications need to be made to the Grafana alerts for some metrics and logs, as not all were not firing correctly.

These changes will be made by Dane.
```

## Impact

```md
For 78 hrs 35 mins between 21:00 UTC on 2026/12/07 and 03:35 UTC on 2026/12/11, simulated users experienced this incident.

This incident affected all customers purchasing a JWT-Pizza (100% of simulated users), who experienced the correct chaos conditions 14 times, and the incorrect conditions between 100-200 times.
```

## Timeline

```md
All times are UTC.

2026/12/07

- _05:00_ - Grafana metrics and log alert testing finished
- _21:00_ - Chaos test begins

2026/12/08

- _00:15_ - Dane met with Professor Jensen and realized he had neglected to simulate traffic during the monitoring window

2026/12/11

- _02:50_ - Began simulating traffic to pizza.dp453.click
- _03:15_ - Alert testing flag turned off single request testing began
- _03:30_ - Ran last pizza creation request
- _03:33_ - Found the link that would deactivate chaos
- _03:35_ - Confirmed that pizza creation at factory succeeds
```

## Response

```md
After initiating a Chaos request on 2026/12/07 at 05:00 UTC, Dane monitored Grafana while attending classes. After meeting with Professor Jensen and realizing that the Chaos trigger was missed, came online at 02:50 UTC on 2026/12/11 to simulate traffic and monitor Grafana.
```

## Root cause

```md
The cause of the incident was a request for chaos, and a misunderstanding of the requirements for the chaos to successfully affect the system. Better tests can be performed in the future as a result of a better understanding of the JWT-Pizza system.
```

## Resolution

```md
The chaos was resolved by locating the link sent as a response to a pizza creation request which contacted the JWT-Pizza factory and resolved the Chaos preventing pizza creations from occuring.
```

## Prevention

```md
When testing is finished, turn off the local chaos flag. When waiting for Chaos to occur, make sure that there is traffic being simulated so that the errors will appear when the traffic begins to fail.
```

## Action items

```md
1. Correct faulty alerts in Grafana (Latency and log alerts were firing when no data was detected, and the service down alert was configured to watch those metrics, causing it to fail when they did which resulted in a false positive)
2. Properly simulate traffic when waiting to observe Chaos

Both action items will be performed by Dane
```
