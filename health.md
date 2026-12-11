# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.10 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.00 | per second |
| Latency P50 (chart: Latency, p50) | 10 | ms |
| Latency P99 (chart: Latency, p99) | 44 | ms |

Failures I caused on purpose: 3 of my 20 calls (burst 2026-12-11 16:29:14 to 16:29:16 UTC): call 4 with a wrong token (401), call 11 with a required field left out (400), and call 17 with a timeout far too short (no answer in time, no status code). Each returned "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; all 17 returned status 200 with a score). Measured from my side in `calls.json`, the 17 unbroken calls took 54 to 141 ms (P50 92 ms).

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my unbroken calls failed (0 of 17, limit 15%) and P99 latency was 44 ms (limit 30,000 ms), so the endpoint is within both limits. My 3 broken calls (wrong token, missing field, too-short timeout) failed because I broke them on purpose, not because of the endpoint, so they don't count against it.
