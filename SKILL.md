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

Returns individual measurement readings from the scale, blood pressure monitor, thermometer, etc. Use for weight, body composition, blood pressure, heart rate spot-checks, and SpO2.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `meastype` | Comma-separated type codes (omit for all) | `meastype=1,6,8` |
| `category` | `1` = real measurements (default), `2` = user goals | `category=1` |
| `startdate` | Unix timestamp — oldest reading to include | `startdate=1700000000` |
| `enddate` | Unix timestamp — newest reading to include | `enddate=1700086400` |
| `lastupdate` | Unix timestamp — only readings newer than this | `lastupdate=1700000000` |
| `offset` | Pagination offset (see Pagination section) | `offset=50` |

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
| 12 | Temperature | °C |
| 54 | SpO2 | % |
| 71 | Body temperature | °C |
| 73 | Skin temperature | °C |
| 76 | Muscle mass | kg |
| 77 | Hydration | kg |
| 88 | Bone mass | kg |
| 91 | Pulse wave velocity | m/s |
| 123 | VO2 max | ml/min/kg |

> **Value decoding:** all values are integers with a `unit` exponent applied as `real_value = value × 10^unit`.
> Example: `value: 7050, unit: -2` → `70.50 kg`. Use `jq` to decode: `.body.measuregrps[].measures[] | .value * pow(10; .unit)`

**Response structure:**
```json
{
  "status": 0,
  "body": {
    "updatetime": 1700000000,
    "timezone": "Europe/Paris",
    "measuregrps": [
      {
        "grpid": 12345,
        "date": 1700000000,
        "category": 1,
        "deviceid": "abc123",
        "measures": [
          { "value": 7050, "type": 1, "unit": -2 }
        ]
      }
    ],
    "more": 0,
    "offset": 0
  }
}
```

**Examples:**

```bash
# Latest readings across all measurement types
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my latest health metrics"

# Weight readings for the past 30 days
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my weight trend this month" \
  --payload "meastype=1&category=1&startdate=$(date -d '30 days ago' +%s 2>/dev/null || date -v-30d +%s)&enddate=$(date +%s)"

# Blood pressure (diastolic + systolic together)
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "check my blood pressure history" \
  --payload "meastype=9,10&category=1&startdate=$(date -d '90 days ago' +%s 2>/dev/null || date -v-90d +%s)&enddate=$(date +%s)"

# Full body composition snapshot (weight + fat + muscle + hydration + bone)
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "show my body composition" \
  --payload "meastype=1,5,6,8,76,77,88&category=1"

# Heart rate spot-checks from the past week
skills/withings/scripts/withings.sh \
  --endpoint /measure \
  --action getmeas \
  --intent "check my resting heart rate this week" \
  --payload "meastype=11&startdate=$(date -d '7 days ago' +%s 2>/dev/null || date -v-7d +%s)&enddate=$(date +%s)"

# Extract decoded weight values with jq
skills/withings/scripts/withings.sh \
  --endpoint /measure --action getmeas \
  --intent "get my weights" \
  --payload "meastype=1" \
  | jq '.body.measuregrps[] | {date: .date, kg: (.measures[0].value * pow(10; .measures[0].unit | tonumber))}'
```

---

### Daily activity summary — `/v2/measure` · action `getactivity`

Returns per-day totals: steps, distance, calories burned, active duration, elevation, and heart rate zones. Covers up to 200 days per request.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date `YYYY-MM-DD` | `startdateymd=2024-01-01` |
| `enddateymd` | End date `YYYY-MM-DD` | `enddateymd=2024-01-07` |
| `lastupdate` | Unix timestamp — only days updated since | `lastupdate=1700000000` |
| `data_fields` | Comma-separated fields to return (default: all) | `data_fields=steps,calories` |
| `offset` | Pagination offset | `offset=20` |

**Available `data_fields`:**

| Field | Description | Unit |
|-------|-------------|------|
| `steps` | Step count | count |
| `distance` | Distance travelled | metres |
| `elevation` | Floors climbed | count |
| `soft` | Light activity duration | seconds |
| `moderate` | Moderate activity duration | seconds |
| `intense` | Intense activity duration | seconds |
| `active` | `moderate + intense` combined | seconds |
| `calories` | Active calories burned | kcal |
| `totalcalories` | Total calories (active + BMR) | kcal |
| `hr_average` | Average heart rate | bpm |
| `hr_min` | Minimum heart rate | bpm |
| `hr_max` | Maximum heart rate | bpm |
| `hr_zone_0` | Time in light zone (<50% HRmax) | seconds |
| `hr_zone_1` | Time in moderate zone (50–60%) | seconds |
| `hr_zone_2` | Time in intense zone (60–70%) | seconds |
| `hr_zone_3` | Time in maximal zone (>70%) | seconds |

**Response structure:**
```json
{
  "status": 0,
  "body": {
    "activities": [
      {
        "date": "2024-01-15",
        "timezone": "Europe/Paris",
        "steps": 8432,
        "distance": 6100,
        "calories": 312.5,
        "totalcalories": 2100,
        "active": 2700,
        "hr_average": 72,
        "hr_zone_0": 1800,
        "hr_zone_1": 600,
        "hr_zone_2": 300
      }
    ],
    "more": false,
    "offset": 0
  }
}
```

**Examples:**

```bash
# Steps and calories for the past 7 days
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "show my activity this week" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d 2>/dev/null || date -v-7d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=steps,distance,calories,active"

# Full activity breakdown with heart rate zones for the past month
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "analyse my training intensity this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=steps,calories,active,hr_average,hr_zone_0,hr_zone_1,hr_zone_2,hr_zone_3"

# Average daily steps — extract with jq
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getactivity \
  --intent "calculate average steps" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=steps" \
  | jq '[.body.activities[].steps] | add / length'
```

---

### Intraday activity — `/v2/measure` · action `getintradayactivity`

Returns minute-by-minute steps and heart rate within a single window. **Maximum range: 24 hours.** Use for granular movement or heart rate pattern analysis throughout a specific day.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp (start of window) | `startdate=1700000000` |
| `enddate` | Unix timestamp (max 24 h later) | `enddate=1700086400` |
| `data_fields` | `steps`, `elevation`, `calories`, `heart_rate`, `spo2_auto`, `duration` | `data_fields=steps,heart_rate` |

**Examples:**

```bash
# Steps + heart rate throughout today (from midnight to now)
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getintradayactivity \
  --intent "show my activity and heart rate throughout today" \
  --payload "startdate=$(date -d 'today 00:00' +%s 2>/dev/null || date -v0H -v0M -v0S +%s)&enddate=$(date +%s)&data_fields=steps,heart_rate,calories"

# Heart rate pattern during yesterday's afternoon
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getintradayactivity \
  --intent "check heart rate pattern yesterday afternoon" \
  --payload "startdate=$(date -d 'yesterday 12:00' +%s 2>/dev/null || date -v-1d -v12H -v0M -v0S +%s)&enddate=$(date -d 'yesterday 18:00' +%s 2>/dev/null || date -v-1d -v18H -v0M -v0S +%s)&data_fields=heart_rate,steps"
```

---

### Workout sessions — `/v2/measure` · action `getworkouts`

Returns individual workout records with sport type, start/end times, duration, and per-workout metrics. Each workout has a `category` field identifying the sport.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date `YYYY-MM-DD` | `startdateymd=2024-01-01` |
| `enddateymd` | End date `YYYY-MM-DD` | `enddateymd=2024-01-31` |
| `data_fields` | Metrics to return | `data_fields=calories,hr_average` |
| `offset` | Pagination offset | `offset=20` |

**Available `data_fields`:**

| Field | Description | Unit |
|-------|-------------|------|
| `effduration` | Effective duration (excludes pauses) | seconds |
| `calories` | Active calories burned | kcal |
| `distance` | Distance covered | metres |
| `steps` | Step count | count |
| `elevation` | Elevation gain | metres |
| `intensity` | Intensity score | 0–100 |
| `hr_average` | Average heart rate | bpm |
| `hr_min` | Minimum heart rate | bpm |
| `hr_max` | Maximum heart rate | bpm |
| `hr_zone_0`–`hr_zone_3` | Time in each heart rate zone | seconds |
| `pause_duration` | Total pause time | seconds |
| `algo_pause_duration` | Auto-detected pause time | seconds |
| `spo2_average` | Average SpO2 during workout | % |
| `pool_laps` | Laps (swimming) | count |
| `strokes` | Strokes (swimming) | count |
| `pool_length` | Pool length (swimming) | metres |

**Common sport category codes:**

| Code | Sport | Code | Sport |
|------|-------|------|-------|
| 1 | Walk | 2 | Run |
| 3 | Hiking | 6 | Cycling |
| 7 | Swimming | 16 | Weight training |
| 17 | Calisthenics | 18 | Elliptical |
| 28 | Yoga | 34 | Skiing |
| 35 | Snowboarding | 36 | Other |
| 187 | Rowing | 195 | Climbing |
| 307 | Indoor running | 308 | Indoor cycling |

**Response structure:**
```json
{
  "status": 0,
  "body": {
    "series": [
      {
        "id": 98765,
        "category": 2,
        "startdate": 1700000000,
        "enddate": 1700003600,
        "date": "2024-01-15",
        "data": {
          "effduration": 3540,
          "calories": 420.5,
          "distance": 8200,
          "hr_average": 158,
          "hr_max": 182,
          "hr_zone_2": 1800,
          "hr_zone_3": 900
        }
      }
    ],
    "more": false,
    "offset": 0
  }
}
```

**Examples:**

```bash
# All workouts this month with heart rate and calorie data
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getworkouts \
  --intent "show my workout history this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=effduration,calories,distance,hr_average,hr_max,hr_zone_0,hr_zone_1,hr_zone_2,hr_zone_3"

# Running workouts only — filter by category after fetching
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getworkouts \
  --intent "review my running sessions" \
  --payload "startdateymd=$(date -d '90 days ago' +%Y-%m-%d 2>/dev/null || date -v-90d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=effduration,distance,calories,hr_average" \
  | jq '.body.series[] | select(.category == 2) | {date: .date, distance_km: (.data.distance / 1000), duration_min: (.data.effduration / 60), avg_hr: .data.hr_average}'

# Total calories burned across all workouts this week
skills/withings/scripts/withings.sh \
  --endpoint /v2/measure \
  --action getworkouts \
  --intent "total workout calories this week" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d 2>/dev/null || date -v-7d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=calories" \
  | jq '[.body.series[].data.calories] | add'
```

---

### Sleep summary — `/v2/sleep` · action `getsummary`

Returns one record per night with quality scores and stage durations. Best starting point for any sleep-related question. All duration fields are in **seconds**.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdateymd` | Start date `YYYY-MM-DD` | `startdateymd=2024-01-01` |
| `enddateymd` | End date `YYYY-MM-DD` | `enddateymd=2024-01-07` |
| `lastupdate` | Unix timestamp | `lastupdate=1700000000` |
| `data_fields` | Metrics to return | see table below |
| `offset` | Pagination offset | `offset=10` |

**Available `data_fields`:**

| Field | Description | Unit |
|-------|-------------|------|
| `sleep_score` | Overall sleep score | 0–100 |
| `sleep_efficiency` | % of time in bed actually sleeping | % |
| `sleep_latency` | Time to fall asleep | seconds |
| `total_sleep_time` | Total time asleep | seconds |
| `total_timeinbed` | Total time in bed | seconds |
| `waso` | Wake after sleep onset | seconds |
| `asleepduration` | Time asleep (alias) | seconds |
| `lightsleepduration` | Time in light sleep | seconds |
| `deepsleepduration` | Time in deep sleep | seconds |
| `remsleepduration` | Time in REM sleep | seconds |
| `nb_rem_episodes` | Number of REM episodes | count |
| `wakeupcount` | Times woken up | count |
| `wakeupduration` | Total time awake after sleep onset | seconds |
| `out_of_bed_count` | Times out of bed | count |
| `durationtosleep` | Time to fall asleep | seconds |
| `durationtowakeup` | Time from last wakeup to getting up | seconds |
| `hr_average` | Average heart rate during sleep | bpm |
| `hr_min` | Minimum heart rate | bpm |
| `hr_max` | Maximum heart rate | bpm |
| `rr_average` | Average respiration rate | breaths/min |
| `rr_min` | Minimum respiration rate | breaths/min |
| `rr_max` | Maximum respiration rate | breaths/min |
| `snoring` | Total snoring duration | seconds |
| `snoringepisodecount` | Number of snoring episodes (≥1 min) | count |
| `breathing_disturbances_intensity` | Breathing disturbance score | 0–100 |
| `night_events` | Night event count | count |

**Response structure:**
```json
{
  "status": 0,
  "body": {
    "series": [
      {
        "date": "2024-01-15",
        "startdate": 1705276800,
        "enddate": 1705305600,
        "timezone": "Europe/Paris",
        "data": {
          "sleep_score": 78,
          "sleep_efficiency": 88,
          "total_sleep_time": 25560,
          "deepsleepduration": 5400,
          "remsleepduration": 7200,
          "lightsleepduration": 12960,
          "wakeupcount": 2,
          "hr_average": 58,
          "snoring": 0
        }
      }
    ],
    "more": false,
    "offset": 0
  }
}
```

**Examples:**

```bash
# Sleep quality overview for the past 7 nights
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "how well did I sleep last week" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d 2>/dev/null || date -v-7d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=sleep_score,sleep_efficiency,total_sleep_time,deepsleepduration,remsleepduration,wakeupcount,hr_average"

# Full sleep breakdown with snoring and breathing for the past month
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "analyse my sleep quality this month" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=sleep_score,sleep_efficiency,deepsleepduration,remsleepduration,wakeupcount,snoring,breathing_disturbances_intensity,hr_average,rr_average"

# Average sleep score for the past month
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "what is my average sleep score" \
  --payload "startdateymd=$(date -d '30 days ago' +%Y-%m-%d 2>/dev/null || date -v-30d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=sleep_score" \
  | jq '[.body.series[].data.sleep_score] | add / length'

# Convert sleep durations to hours for readability
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action getsummary \
  --intent "show sleep stages as hours" \
  --payload "startdateymd=$(date -d '7 days ago' +%Y-%m-%d 2>/dev/null || date -v-7d +%Y-%m-%d)&enddateymd=$(date +%Y-%m-%d)&data_fields=total_sleep_time,deepsleepduration,remsleepduration,lightsleepduration" \
  | jq '.body.series[] | {date: .date, total_h: (.data.total_sleep_time / 3600 * 10 | round / 10), deep_h: (.data.deepsleepduration / 3600 * 10 | round / 10), rem_h: (.data.remsleepduration / 3600 * 10 | round / 10)}'
```

---

### Sleep time series — `/v2/sleep` · action `get`

Returns the minute-level sleep state sequence (awake / light / deep / REM) for a single night window, plus optional heart rate and respiration time series. Use when you need detail beyond nightly summaries.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp (night start) | `startdate=1700000000` |
| `enddate` | Unix timestamp (morning end) | `enddate=1700043200` |
| `data_fields` | `hr`, `rr`, `snoring` | `data_fields=hr,rr` |

**Sleep state values:** `0` = awake, `1` = light sleep, `2` = deep sleep, `3` = REM

**Example:**

```bash
# Granular sleep stages + heart rate for last night
skills/withings/scripts/withings.sh \
  --endpoint /v2/sleep \
  --action get \
  --intent "show detailed sleep stages for last night" \
  --payload "startdate=$(date -d 'yesterday 20:00' +%s 2>/dev/null || date -v-1d -v20H -v0M -v0S +%s)&enddate=$(date -d 'today 10:00' +%s 2>/dev/null || date -v10H -v0M -v0S +%s)&data_fields=hr,rr,snoring"
```

---

### Heart rate / ECG recordings — `/v2/heart` · action `list`

Returns ECG recordings and resting heart rate measurements taken by a Withings ScanWatch or BPM device. Each record includes an `afib` classification and a `signalid` you can use to fetch the raw ECG signal.

**Key parameters:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `startdate` | Unix timestamp | `startdate=1700000000` |
| `enddate` | Unix timestamp | `enddate=1700086400` |
| `offset` | Pagination offset | `offset=20` |

**AFib classification values:** `0` = no AFib detected, `1` = AFib detected, `2` = inconclusive

**Response structure:**
```json
{
  "status": 0,
  "body": {
    "series": [
      {
        "timestamp": 1700000000,
        "heart_rate": 62,
        "deviceid": "abc123",
        "model": 44,
        "ecg": {
          "signalid": 456789,
          "afib": 0
        },
        "modified": 1700000100
      }
    ],
    "more": false,
    "offset": 0
  }
}
```

**Examples:**

```bash
# All ECG recordings from the past month
skills/withings/scripts/withings.sh \
  --endpoint /v2/heart \
  --action list \
  --intent "list my ECG and heart rate recordings" \
  --payload "startdate=$(date -d '30 days ago' +%s 2>/dev/null || date -v-30d +%s)&enddate=$(date +%s)"

# Check for any AFib flags in past 3 months
skills/withings/scripts/withings.sh \
  --endpoint /v2/heart \
  --action list \
  --intent "check for atrial fibrillation flags" \
  --payload "startdate=$(date -d '90 days ago' +%s 2>/dev/null || date -v-90d +%s)&enddate=$(date +%s)" \
  | jq '.body.series[] | select(.ecg.afib == 1) | {timestamp: .timestamp, heart_rate: .heart_rate}'
```

---

### Account and devices — `/v2/user` · action `getdevice`

Returns the list of devices linked to the account, their model, battery level, and last sync time.

**Example:**

```bash
# List all connected Withings devices
skills/withings/scripts/withings.sh \
  --endpoint /v2/user \
  --action getdevice \
  --intent "show connected Withings devices"

# Show only the device model and last sync
skills/withings/scripts/withings.sh \
  --endpoint /v2/user \
  --action getdevice \
  --intent "check when devices last synced" \
  | jq '.body.devices[] | {type: .type, model: .model, last_session_date: .last_session_date, battery: .battery}'
```

---

### Webhooks — `/v2/notify` · actions `subscribe` / `revoke`

Register or remove a webhook to receive push notifications when new measurements arrive.
Requires `--scope write`.

**Common `appli` values:** `1` = weight, `4` = heart rate, `16` = sleep, `44` = activity, `46` = ECG

**Examples:**

```bash
# Subscribe to new weight measurement events
skills/withings/scripts/withings.sh \
  --endpoint /v2/notify \
  --action subscribe \
  --scope write \
  --intent "set up weight measurement notifications" \
  --payload "callbackurl=https%3A%2F%2Fyourserver.com%2Fhook&appli=1&comment=weight+updates"

# Remove a webhook
skills/withings/scripts/withings.sh \
  --endpoint /v2/notify \
  --action revoke \
  --scope write \
  --intent "remove weight notification webhook" \
  --payload "callbackurl=https%3A%2F%2Fyourserver.com%2Fhook&appli=1"
```

---

## Pagination

If the response contains `"more": 1` (or `true`), there are additional pages. Re-request with the `offset` value from the response:

```bash
# First page
skills/withings/scripts/withings.sh \
  --endpoint /measure --action getmeas \
  --intent "get all weight readings" \
  --payload "meastype=1&category=1"

# Next page — use the offset value returned in the previous response
skills/withings/scripts/withings.sh \
  --endpoint /measure --action getmeas \
  --intent "get all weight readings" \
  --payload "meastype=1&category=1&offset=50"
```

---

## macOS date compatibility

On macOS, `date -d` is not available. Use `date -v` instead:

```bash
# Linux
date -d '7 days ago' +%s
date -d '7 days ago' +%Y-%m-%d

# macOS
date -v-7d +%s
date -v-7d +%Y-%m-%d
```

The examples above use `2>/dev/null || date -v...` to work on both platforms.

> **Always pre-compute timestamps** — never inline `$(date ...)` inside `--payload`. If the subshell fails silently, the parameter arrives empty and Withings returns status 503 "Missing params".
>
> ```bash
> # Correct — timestamp in a variable first
> SINCE=$(date -d '24 hours ago' +%s 2>/dev/null || date -v-24H +%s)
> skills/withings/scripts/withings.sh --endpoint /measure --action getmeas \
>   --intent "..." --payload "lastupdate=${SINCE}"
>
> # Wrong — inline expansion can silently produce an empty value
> skills/withings/scripts/withings.sh --endpoint /measure --action getmeas \
>   --intent "..." --payload "lastupdate=$(date -d '24 hours ago' +%s)"
> ```

---

## Intent

`--intent` is the **session intent** — why the user asked, not what API call you are making. The proxy logs this as the audit reason for every token in the session. Use the same intent for every call within a single user request.

```
--intent "show my health summary for last month"   ✓  user's goal
--intent "call getmeas endpoint"                   ✗  describes the API call
--intent "get measurements"                        ✗  too vague
```
