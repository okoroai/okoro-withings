---
name: withings
description: "Query health data from Withings devices — weight, body composition, blood pressure, heart rate, sleep, and activity."
version: 1.0.0

# Claude Code fields
argument-hint: "--endpoint /<resource> --action <action> --intent \"user's goal, not the API call\""
allowed-tools: Bash

# OpenClaw fields
metadata:
  openclaw:
    requires:
      env:
        - OKORO_SERVICE_TOKEN
      bins:
        - curl
        - jq
    primaryEnv: OKORO_SERVICE_TOKEN
    homepage: https://okoro.ai
    os:
      - darwin
      - linux
---

You have access to the Withings skill via the Okoro proxy. Use `scripts/withings.sh` for all
Withings API operations. The script caches the session token and refreshes it automatically on expiry.

> **Note:** The Withings API uses POST for all requests, including data reads. The `--action`
> parameter is required and routes to the specific operation (e.g. `getmeas`, `getactivity`).

## Usage

```bash
skills/withings/scripts/withings.sh \
  --endpoint <path> \
  --action   <action> \
  --intent   <text> \
  [--scope   read|write] \
  [--payload <form-encoded-params>]
```

- **endpoint** — Withings API path (e.g. `/measure`, `/v2/sleep`)
- **action** — Withings action name that routes the call (e.g. `getmeas`, `getsummary`)
- **intent** — the session intent: the user's overall goal for this conversation (not a description of the API call)
- **scope** — defaults to `read`; set `write` for notification management
- **payload** — additional URL-encoded parameters (e.g. `meastype=1&startdate=1700000000&enddate=1700086400`)

## Key endpoints and actions

| Action | Endpoint | Description | Min scope |
|--------|----------|-------------|-----------|
| `getmeas` | `/measure` | Body measurements (weight, BP, heart rate, SpO2, etc.) | `read` |
| `getactivity` | `/v2/measure` | Daily activity summary (steps, calories, distance) | `read` |
| `getintradayactivity` | `/v2/measure` | Intraday heart rate and steps | `read` |
| `getworkouts` | `/v2/measure` | Workout sessions | `read` |
| `getsummary` | `/v2/sleep` | Sleep summary (duration, efficiency, HR, stages) | `read` |
| `get` | `/v2/sleep` | Granular sleep state time series | `read` |
| `list` | `/v2/heart` | Heart rate / ECG recordings | `read` |
| `getdevice` | `/v2/user` | Linked devices and account info | `read` |
| `subscribe` | `/v2/notify` | Register a webhook | `write` |
| `revoke` | `/v2/notify` | Remove a webhook | `write` |

## Measurement type codes (`meastype`)

| Code | Measurement | Unit |
|------|-------------|------|
| 1 | Weight | kg |
| 4 | Height | m |
| 5 | Fat-free mass | kg |
| 6 | Fat ratio | % |
| 8 | Fat mass weight | kg |
| 9 | Diastolic blood pressure | mmHg |
| 10 | Systolic blood pressure | mmHg |
| 11 | Heart rate / pulse | bpm |
| 54 | SpO2 | % |
| 76 | Muscle mass | kg |
| 77 | Hydration | kg |
| 88 | Bone mass | kg |
| 91 | Pulse wave velocity | m/s |
| 123 | VO2 max | — |

> Values are returned as integers with a `unit` exponent: `real_value = value × 10^unit`
> (e.g. `value: 7050, unit: -2` → 70.50 kg).

## Typical workflows

**Get all latest measurements:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my latest health metrics"
```

**Get weight for a date range:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my weight trend this month" \
  --payload "meastype=1&category=1&startdate=1700000000&enddate=1700086400"
```

**Get blood pressure readings:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "check my blood pressure history" \
  --payload "meastype=9,10&category=1"
```

**Get daily activity summary:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "summarise my activity this week" \
  --payload "startdateymd=2024-01-01&enddateymd=2024-01-07&data_fields=steps,distance,calories"
```

**Get sleep summary:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "how well did I sleep last week" \
  --payload "startdateymd=2024-01-01&enddateymd=2024-01-07&data_fields=total_sleep_time,sleep_efficiency,hr_average,deepsleepduration,sleep_score"
```

**Get heart rate / ECG recordings:**
```bash
skills/withings/scripts/withings.sh \
  --endpoint /v2/heart \
  --action list \
  --intent "list my ECG recordings" \
  --payload "startdate=1700000000&enddate=1700086400"
```

## Pagination

If the response contains `"more": 1`, there are additional pages. Re-request with the
returned `offset` value appended to `--payload`:

```bash
--payload "meastype=1&category=1&offset=50"
```

## Token & scope

`OKORO_SERVICE_TOKEN` must have at least the required scope level: `read` < `write`

All data-read operations (`getmeas`, `getactivity`, `getsummary`, etc.) use `read` scope.
Webhook management (`subscribe`, `revoke`) requires `write` — pass `--scope write` explicitly.

## Intent

`--intent` is the **session intent** — the user's overall goal for this conversation, not a description of the individual API call. It is logged by the proxy as the audit reason for every token issued in this session. Pass the same value for every call you make within a single user request.

```
--intent "show my health summary for last month"   ✓  (why the user asked)
--intent "call getmeas endpoint"                   ✗  (describes the API call)
--intent "get measurements"                        ✗  (too vague, still call-level)
```
