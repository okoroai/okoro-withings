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

You have access to the Withings skill via the Okoro proxy. Use `skills/withings/scripts/withings.sh` for all Withings API operations. The script caches the session token and refreshes it automatically on expiry.

> **Note:** The Withings API uses POST for all requests — including reads. The `--action` parameter is required and routes the call to the specific Withings operation.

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
- **action** — routes the call server-side (e.g. `getmeas`, `getsummary`)
- **intent** — the user's overall goal for this conversation (not an API description)
- **scope** — defaults to `read`; use `write` only for webhook management
- **payload** — additional URL-encoded parameters appended to the request body

---

## Endpoints reference

### Body measurements — `/measure` · action `getmeas`

Returns individual measurement readings from the scale, blood pressure monitor, etc.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `meastype` | Comma-separated measurement type codes (omit for all) | `meastype=1,6,8` |
| `category` | `1` = real measurements (default), `2` = user goals | `category=1` |
| `startdate` | Unix timestamp — oldest reading to include | `startdate=1700000000` |
| `enddate` | Unix timestamp — newest reading to include | `enddate=1700086400` |
| `lastupdate` | Unix timestamp — only readings newer than this | `lastupdate=1700000000` |
| `offset` | Pagination offset | `offset=50` |

**Measurement type codes:**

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

> **Value decoding:** values are integers with a `unit` exponent. `real_value = value × 10^unit`
> e.g. `value: 7050, unit: -2` → 70.50 kg

**Examples:**

```bash
# All latest measurements (no date filter)
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my latest health metrics"

# Weight readings for a specific month (use real Unix timestamps)
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my weight trend this month" \
  --payload "meastype=1&category=1&startdate=$(date -d '30 days ago' +%s)&enddate=$(date +%s)"

# Blood pressure only
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "check my blood pressure history" \
  --payload "meastype=9,10&category=1"

# Body composition snapshot (weight + fat + muscle + hydration)
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my body composition" \
  --payload "meastype=1,5,6,8,76,77,88&category=1"
```

---

### Daily activity summary — `/v2/measure` · action `getactivity`

Returns per-day aggregates: steps, calories, distance, elevation, active duration.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date YYYY-MM-DD | `startdateymd=2024-01-01` |
| `enddateymd` | End date YYYY-MM-DD | `enddateymd=2024-01-07` |
| `lastupdate` | Unix timestamp — only days updated since | `lastupdate=1700000000` |
| `data_fields` | Comma-separated fields to return (default: all) | `data_fields=steps,calories,distance` |
| `offset` | Pagination offset | `offset=20` |

**Available `data_fields`:** `steps`, `distance`, `elevation`, `soft`, `moderate`, `intense`, `active`, `calories`, `totalcalories`, `hr_average`, `hr_min`, `hr_max`, `hr_zone_0`, `hr_zone_1`, `hr_zone_2`, `hr_zone_3`

**Examples:**

```bash
# Steps and calories for the past 7 days
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "show my activity this week" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=steps,calories,distance,active"

# Full activity breakdown including heart rate zones
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "analyse my workout intensity this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=steps,calories,hr_average,hr_zone_0,hr_zone_1,hr_zone_2,hr_zone_3"
```

---

### Intraday activity — `/v2/measure` · action `getintradayactivity`

Returns minute-by-minute steps and heart rate within a 24-hour window. Maximum range: 24 hours.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp (start of window) | `startdate=1700000000` |
| `enddate` | Unix timestamp (max 24 h later) | `enddate=1700086400` |
| `data_fields` | `steps`, `elevation`, `calories`, `heart_rate`, `spo2_auto`, `duration` | `data_fields=steps,heart_rate` |

**Example:**

```bash
# Intraday steps + heart rate for today
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getintradayactivity \
  --intent "show my activity and heart rate throughout today" \
  --payload "startdate=$(date -d 'today 00:00' +%s)&enddate=$(date +%s)&data_fields=steps,heart_rate,calories"
```

---

### Workout sessions — `/v2/measure` · action `getworkouts`

Returns individual workout records with sport type, duration, and metrics.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date YYYY-MM-DD | `startdateymd=2024-01-01` |
| `enddateymd` | End date YYYY-MM-DD | `enddateymd=2024-01-31` |
| `data_fields` | `calories`, `intensity`, `manual_distance`, `hr_average`, `hr_min`, `hr_max`, `hr_zone_0`–`hr_zone_3`, `pause_duration`, `algo_pause_duration`, `spo2_average`, `steps` | `data_fields=calories,hr_average,intensity` |

**Example:**

```bash
# All workouts this month with heart rate data
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getworkouts \
  --intent "show my workout history this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=calories,hr_average,hr_max,intensity,steps"
```

---

### Sleep summary — `/v2/sleep` · action `getsummary`

Returns per-night sleep quality scores and stage durations. Best endpoint for high-level sleep analysis.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date YYYY-MM-DD | `startdateymd=2024-01-01` |
| `enddateymd` | End date YYYY-MM-DD | `enddateymd=2024-01-07` |
| `lastupdate` | Unix timestamp | `lastupdate=1700000000` |
| `data_fields` | Fields to return | see below |

**Available `data_fields`:** `total_sleep_time`, `total_timeinbed`, `sleep_efficiency`, `sleep_latency`, `sleep_score`, `wakeupcount`, `wakeup_duration`, `lightsleepduration`, `deepsleepduration`, `remsleepduration`, `hr_average`, `hr_min`, `hr_max`, `rr_average`, `rr_min`, `rr_max`, `breathing_disturbances_intensity`, `snoring`, `snoringepisodecount`

**Examples:**

```bash
# Sleep quality for the past week
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "how well did I sleep last week" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=total_sleep_time,sleep_efficiency,sleep_score,deepsleepduration,remsleepduration,hr_average"

# Full sleep breakdown including snoring and breathing
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "analyse my sleep quality this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=sleep_score,sleep_efficiency,deepsleepduration,remsleepduration,wakeupcount,snoring,breathing_disturbances_intensity,hr_average"
```

---

### Sleep time series — `/v2/sleep` · action `get`

Returns the granular sleep-stage time series for a single night. Use when you need minute-level detail rather than a nightly summary.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp (night start) | `startdate=1700000000` |
| `enddate` | Unix timestamp (morning end) | `enddate=1700043200` |
| `data_fields` | `hr`, `rr`, `snoring`, `sdnn_1`, `rmssd` | `data_fields=hr,rr,snoring` |

**Example:**

```bash
# Granular sleep data for last night
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action get \
  --intent "show detailed sleep stages for last night" \
  --payload "startdate=$(date -d 'yesterday 20:00' +%s)&enddate=$(date -d 'today 10:00' +%s)&data_fields=hr,rr,snoring"
```

---

### Heart rate / ECG — `/v2/heart` · action `list`

Returns ECG recordings and resting heart rate measurements taken by a Withings watch or BPM device.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp | `startdate=1700000000` |
| `enddate` | Unix timestamp | `enddate=1700086400` |
| `offset` | Pagination offset | `offset=20` |

**Example:**

```bash
# ECG and heart rate recordings for the past month
skills/withings/scripts/withings.sh \
  --endpoint /v2/heart \
  --action list \
  --intent "list my ECG and heart rate recordings" \
  --payload "startdate=$(date -d '30 days ago' +%s)&enddate=$(date +%s)"
```

---

### Account and devices — `/v2/user` · action `getdevice`

Returns the list of devices linked to the account (scale, watch, BPM cuff, etc.) and their last sync time.

**Example:**

```bash
# List connected devices
skills/withings/scripts/withings.sh \
  --endpoint /v2/user \
  --action getdevice \
  --intent "show connected Withings devices"
```

---

### Webhooks — `/v2/notify` · actions `subscribe` / `revoke`

Register or remove a webhook to receive push notifications when new measurements arrive.
Requires `--scope write`.

**Example:**

```bash
# Subscribe to weight measurement updates
skills/withings/scripts/withings.sh \
  --endpoint /v2/notify \
  --action subscribe \
  --scope write \
  --intent "set up weight measurement notifications" \
  --payload "callbackurl=https%3A%2F%2Fyourserver.com%2Fhook&appli=1&comment=weight+updates"
```

---

## Pagination

If the response contains `"more": 1`, request the next page by appending the returned `offset` to `--payload`:

```bash
# First page
skills/withings/scripts/withings.sh \
  --endpoint /measure --action getmeas \
  --intent "get all weight readings" \
  --payload "meastype=1&category=1"

# Next page (use the offset value from the previous response)
skills/withings/scripts/withings.sh \
  --endpoint /measure --action getmeas \
  --intent "get all weight readings" \
  --payload "meastype=1&category=1&offset=50"
```

---

## Intent

`--intent` is the **session intent** — why the user asked, not what API call you are making. The proxy logs this as the audit reason for every token in the session. Use the same intent for every call within a single user request.

```
--intent "show my health summary for last month"   ✓  user's goal
--intent "call getmeas endpoint"                   ✗  describes the API call
--intent "get measurements"                        ✗  too vague
```
