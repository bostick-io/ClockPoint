# ClockPoint

**A ServiceNow-native workforce wellness application** built to reframe time tracking from a passive compliance record into an active driver of employee wellbeing and team performance.

Built by a four-person team over six weeks as part of the RiseUp with ServiceNow Veterans Cohort (2026). v1 shipped and demoed successfully on a ServiceNow Personal Developer Instance.

---

## What It Does

ClockPoint runs on three pillars:

**Compliance** — Self-service clock-in, break and lunch tracking, shift timers, and end-of-shift handoff reports. Employees manage their own time. Managers get visibility without chasing.

**Health** — Movement prompts (walk or stretch) fire at clock-in and on a two-hour cadence throughout the shift. Smart skip guards prevent prompts when an employee is on break, near shift end, or was recently prompted. The system respects real work patterns.

**Culture** — Every wellness prompt auto-pairs the employee with a currently-clocked-in teammate. Distributed teams still get human connection built into the workday.

**AI Assistant (headline feature)** — A natural-language search box on the manager dashboard. Managers ask plain-English questions about team wellness ("Who seems most stressed right now?" "When did Bob start declining?") and get grounded, data-backed answers powered by the Anthropic Claude API.

---

## Architecture

One-line summary: **4 custom tables + 6 widgets across 2 portal pages + 1 scheduled job + 1 Script Include + 1 outbound AI call.**

Everything else is a GlideRecord query against those tables.

```
Employee Portal (/sp?id=ptb_clock_in)
├── ptb_widget               — Clock-in, break, lunch, clock-out
├── ptb_wellness_popup       — Movement prompt popup (30s poll)
└── ptb-shift-alert          — End-of-shift report banner (60s poll)

Manager Portal (/sp?id=ptb_manager_dashboard)
├── ptb-manager-dashboard    — KPIs, charts, team status, handoffs
├── ptb-ai-assistant         — Natural language wellness query
└── ptb_manager_wellness_report — 3-day wellness detail log
```

---

## Data Model

Four custom tables power the entire application.

| Table | Purpose |
|---|---|
| `u_time_entry` | One row per shift. Central table — everything else references it. |
| `u_wellness_log` | One row per wellness prompt. `u_status` is the source of truth (pending / completed / skipped). |
| `u_break_log` | One row per break or lunch. |
| `u_shift_config` | Shift type definitions — expected start/end, wellness cadence, alert window. |

---

## AI Assistant

The AI Assistant is a curated-payload pattern, not RAG and not fine-tuning.

**How it works:**
1. Manager types a question in the search box
2. `gatherContext()` assembles a bounded JSON snapshot from all four tables — 14-day, 30-day, 90-day, YTD, and year-over-year buckets per employee
3. A strict system prompt is built with `buildSystemPrompt()`
4. The payload is POSTed to `https://api.anthropic.com/v1/messages` via `sn_ws.RESTMessageV2`
5. The response renders in an answer card on the dashboard

The model never gets database access. It only sees the curated payload. That boundary is what keeps it safe and on-topic.

**Model:** `claude-sonnet-4-5`
**Latency:** 2-3 seconds warm, 5-7 seconds cold
**API key storage:** System Property `x_ptb.anthropic_api_key` (Global scope — never committed to this repo)

---

## Automation

**Scheduled Job — ClockPoint Wellness Interval Check**
Fires on a 2-hour cadence. For each clocked-in employee, checks four skip guards before creating a wellness prompt: currently on break, shift ends in under 15 minutes, recently prompted, no buddy available. Idempotent and concurrent-safe.

**Script Include — WellnessPartnerPicker**
Lives in Global scope with "Accessible from All Application Scopes." Picks a random currently-clocked-in teammate as the wellness buddy. Called as `new global.WellnessPartnerPicker()`.

---

## Tech Stack

- ServiceNow Service Portal (AngularJS widgets)
- ServiceNow GlideRecord / GlideAggregate / GlideDateTime
- ServiceNow Flow Designer / Scheduled Jobs / Script Includes
- Chart.js 3.9.1 (manager dashboard charts)
- Anthropic Claude API (`claude-sonnet-4-5`)
- JavaScript (Rhino engine — ES5 server-side)

---

## Repo Structure

```
clockpoint/
  README.md
  docs/
    architecture.md          — System design and widget interaction map
    schema.md                — Full table and field definitions
    technical-lessons.md     — Hard-won Rhino/ServiceNow gotchas
  update-sets/
    ProjectTBond_v1.xml      — Full update set export (importable to any instance)
  widgets/
    ptb_widget.xml
    ptb_wellness_popup.xml
    ptb-shift-alert.xml
    ptb-manager-dashboard.xml
    ptb-ai-assistant.xml
    ptb_manager_wellness_report.xml
  server/
    WellnessPartnerPicker.js
    ClockPoint_Wellness_Interval_Check.js
  scripts/
    seed_clockpoint_demo_data.js   — Populates 6 years of synthetic demo data
```

---

## Setup (Fresh Instance)

The update set alone is not enough. After importing `ProjectTBond_v1.xml`:

1. Confirm four tables exist: `u_time_entry`, `u_break_log`, `u_wellness_log`, `u_shift_config`
2. Create Script Include `WellnessPartnerPicker` in Global scope — Accessible from All Application Scopes
3. Create System Property `x_ptb.anthropic_api_key` in Global scope with a valid Anthropic API key
4. Create three demo users and capture their sys_ids
5. Update `demoTeamSysIds` in the AI Assistant widget server script with those sys_ids
6. Update the `users` array in `seed_clockpoint_demo_data.js` with the same sys_ids
7. Create groups `PTB Managers` and `PTB Employees` with the right members
8. Verify both portals load: `/sp?id=ptb_clock_in` and `/sp?id=ptb_manager_dashboard`
9. Run the seed script in ProjectTBond scope via Scripts - Background (watch for `=== ALL DONE ===`)
10. Hard-refresh the manager dashboard and ask the AI Assistant a question

See `docs/` for full technical detail.

---

## Security Notes

The Anthropic API key is stored as a ServiceNow System Property (`x_ptb.anthropic_api_key`) and is never logged, returned to the client, or committed to this repo. Add your own key to the system property after setup.

`.gitignore` excludes any local files containing credentials.

---

## Team

Built by Paul Bostick, Lenard Taylor, Alfred Korankye, and Gunner Evans as part of the **RiseUp with ServiceNow Veterans Cohort (2026).**

---

## License

MIT
