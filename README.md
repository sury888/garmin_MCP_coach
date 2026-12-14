# GarminCustomMcp

**A personal, data-driven Garmin AI triathlon coaching system**

GarminCustomMcp is a custom [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that connects an athlete’s real Garmin training and health data to an AI coaching assistant. The goal is not simply to retrieve activities — it is to interpret training history, evaluate performance, monitor recovery, classify intervals, and produce coaching insights grounded in actual data.

This project is under active development as a personal training system, with a longer-term goal of making it reliable enough for other athletes and, eventually, a public product.

---

## Why this exists

Most Garmin integrations stop at “show me my last ride.” Useful coaching requires more:

- How has training load changed over the last month?
- Am I recovering adequately from recent work?
- How much time have I spent in each heart-rate, pace, and power zone?
- Are cycling power and running pace improving?
- How does this week’s training compare with previous weeks?
- What should change about the next session?

GarminCustomMcp is built to answer those questions from **local, verified data** rather than estimates or generic thresholds alone.

---

## Architecture

```
Garmin Connect
      ↓
GarminCustomMcp (MCP server)
      ↓
SQLite (garmin_coach.db)
      ↓
Analytics engines (recovery, load, zones, intervals, performance)
      ↓
MCP tools
      ↓
AI coaching assistant
```

**Core principles**

1. **Local project is the source of truth** — development happens against the real codebase and database, not reconstructed snippets.
2. **Preserve existing functionality** — new work must not break unrelated tools.
3. **Use real Garmin data only** — no fabricated, estimated, or unsupported metrics written as fact.
4. **Regression tests alongside changes** — especially for recovery, performance, and zone logic.
5. **Database safety** — read-only diagnostics first; never overwrite backups or existing valid values.
6. **Targeted delivery** — only changed files are packaged; the full project and database stay local.

---

## Current capabilities

### Data synchronization
- Incremental and historical Garmin activity sync
- Daily health metrics (RHR, HRV, sleep, Body Battery, stress, training readiness)
- Activity detail caching to avoid repeated large API pulls
- Training load history (Garmin-native and threshold-derived TSS-style load)

### Recovery & readiness
- Multi-signal recovery score
- Athlete-specific baselines and trend detection
- Acute / chronic load and ACWR
- Workout-to-next-day recovery relationships
- Daily coaching context that combines recovery, load, and recent training

### Training zones & time-in-zone
- Configurable zones 0–6 for bike (power + HR), run (pace + HR), and swim (pace)
- Zone 0 (recovery) configuration with clear inclusive/exclusive boundary semantics
- Time-in-zone reporting for rolling and calendar periods (last 7 days, week-to-date, month-to-date, etc.)
- Metric selection: power-only, HR-only, pace-only, or combined

### Interval analysis
- Sport-specific short / medium / long classification (configurable)
- Explicit work/recovery lap matching (label-based only — no guessing from duration alone)
- Heart-rate recovery analysis after intervals
- Preference for manual treadmill interval data when present, with safe fallback to Garmin detail streams
- Diagnostics that surface when treadmill activities lack manual intervals

### Performance analytics
- Peak power (bike) and peak pace (run) curves across standard durations
- HR-controlled performance records
- Best-effort queries for arbitrary distances/durations
- Swim performance by verified pool course and unit (yards vs meters kept separate)
- Durability-oriented records (long-session and brick context)
- Local performance record database with resumable batch processing

### Coaching workflow tools
- Daily health and recovery snapshot
- Training summary and health trends
- Planned workout evaluation against current readiness
- `coach_today()`-style decision support that combines recovery, load, trends, and the planned session
- Athlete profile (FTP, threshold pace, CSS, weight, zones)

---

## Active work (as of December 2026)

### Historical cycling average-power recovery

A subset of historical cycling activities were stored with `avg_power = NULL` even when the local activity-detail cache contained enough information to reconstruct a defensible average.

**Completed**
- Identified a startup counter anomaly in Garmin’s cumulative energy stream (`sumAccumulatedPower` briefly reporting the UInt16 sentinel `65535`).
- Implemented a targeted fix that discards only that startup prefix when it matches a strict signature; genuine mid-activity resets are still rejected.
- Added regression tests for the observed patterns and for false-positive cases.
- Recovered and independently verified two real activities (values persisted to SQLite; existing normalized power left untouched).
- Ran a full **read-only audit** of remaining missing-power cycling activities.

**Audit results (current database)**
| Classification | Count | Meaning |
|----------------|------:|---------|
| A – recoverable from direct power samples | 33 | Cache contains usable `directPower` |
| B – recoverable from cumulative counters | 0 | Cumulative path only |
| C – fields present but rejected by current logic | 0 | Needs parser review |
| D – no usable power data in cache | 101 | No power stream or no cache entry |

**Next**
- Add a safe fallback that computes whole-activity average power from valid `directPower` samples when the cumulative-counter path is unavailable.
- Reprocess **only** the 33 Class A activities.
- Independently verify every newly written value.
- Leave Class D activities as `NULL` unless additional Garmin detail data can be obtained; activity names containing wattage text are **not** treated as evidence.

---

## Engineering approach

- **SQLite + SQLAlchemy** for local persistence and schema migrations that do not destroy existing installs.
- **MCP 2.x** server exposing focused tools rather than a single monolithic endpoint.
- **Offline unit tests** for algorithms (zones, intervals, power recovery, period bounds, treadmill diagnostics) so changes can be validated without hitting the Garmin API or mutating the real database.
- **Explicit diagnostics** on successful responses (e.g. treadmill-without-manual-intervals counts) so callers and tests can verify behavior.
- **Data integrity rules**
  - Never invent a metric from an activity name.
  - Never treat a counter reset as valid energy.
  - Never overwrite an existing valid `avg_power`.
  - Prefer read-only audits before any bulk write.

---

## Tech stack

- Python 3.12
- MCP server
- SQLAlchemy + SQLite
- Garmin Connect API (via local client wrapper)
- Virtual environment and local test runners

---

## Project status summary

| Area | Status |
|------|--------|
| Garmin sync & local storage | Implemented |
| Health / recovery analytics | Implemented |
| Training load (ATL/CTL/TSB + Garmin load) | Implemented |
| Training zones & time-in-zone | Implemented (ongoing real-data validation) |
| Interval classification & recovery analysis | Implemented |
| Performance curves & best-effort queries | Implemented (durability path still under validation) |
| Historical avg_power recovery | In progress (audit complete; Class A recovery next) |
| Full daily coaching workflow | Partially implemented; broader validation ongoing |
| Multi-athlete / public product readiness | Long-term goal |

---

## Long-term direction

The system is intended to grow into a dependable AI triathlon coach that can:

- Onboard an athlete (Garmin connection, thresholds, zones, baselines)
- Provide daily readiness and evidence-based session guidance
- Produce weekly/monthly training and recovery reports
- Track performance trends and interval quality over time
- Eventually support multiple athletes with proper data separation and secure credential handling

Reliability, clear data provenance, and conservative interpretation of incomplete data remain higher priorities than feature count.

---


Built as a personal training and software project by an athlete preparing for Ironman-distance racing, with a focus on making coaching decisions that can be traced back to real measurements rather than assumptions.
