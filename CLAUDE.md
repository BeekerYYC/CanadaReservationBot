# CLAUDE.md — context for working on this repo

Read this before changing anything. The README explains *how* the bot works;
this file explains *why it is the way it is*, which is the part that keeps
getting rediscovered the hard way.

**Current status: paused.** The 2026 season is over. Both `schedule:` blocks
are commented out, nothing polls, nothing emails. See "Waking it back up" in
the README.

---

## The job to be done

> When a stranger cancels their Lake O'Hara booking, I want to find out fast
> enough to take the spot, so that I get a trip that is otherwise decided by a
> lottery I lost.

Lake O'Hara Backcountry (Yoho NP) is one of the hardest reservations in Canada.
The season's inventory sells out within minutes of the booking window opening.
The only remaining way in is somebody else's cancellation, which other people
are also watching for.

So the product is not "a reservation monitor." It is **latency**. A bot that
notices a cancellation ten minutes late is worth exactly as much as no bot.

## Goals

1. **Detect a real opening within ~1 minute of it appearing.** Non-negotiable;
   everything else in the design is downstream of this.
2. **Never fail silently.** A bot that reports "no availability" when it is in
   fact broken is worse than no bot, because it buys false confidence for
   months. (This has already happened here — see Failure log.)
3. **Make the alert actionable from a phone, in seconds.** The subject line
   carries the date; the body carries a direct booking link.
4. **Cost nothing and need no babysitting.** No server, no dependencies outside
   the Python standard library, free GitHub Actions minutes.

## Non-goals

- **Auto-booking.** Not attempted. Parks Canada's checkout needs a logged-in
  session and payment; automating it is both brittle and a good way to get the
  account banned. The human clicks the link.
- **Supporting other parks/campgrounds generically.** The constants are
  hard-coded on purpose. A generic tool would have more surface area to get the
  backcountry-zone semantics wrong, which is the one thing that must not happen.
- **A UI, a database, or a hosted service.** Workflow file + two scripts + a
  JSON state file is the whole design budget.

---

## Problem statements

These are the four problems the code actually solves. Each one cost real time
to find, and each one has code defending against it that looks removable but is
not.

### 1. The obvious API endpoint lies about backcountry zones

`/api/availability/map` returns a clean availability code for frontcountry
campgrounds and **hard-codes `5` for every Backcountry Zone resource**, on every
date, regardless of query parameters. A detector built on `== 0` can never fire
for Lake O'Hara. The code looked correct, and the identical logic works one
campground over.

The fix is `/api/availability/resourceDailyAvailability`, which exposes the raw
fields. **A night is open when `availability == 0` AND `restrictionReason` is
not 1 or 2.** The second half matters: out-of-season dates also report
`availability == 0`, so without the guard every date past the season looks like
a cancellation. Full state table is in the README and in the module docstring of
`check_availability.py`.

### 2. A bot can report success for seven months while being structurally broken

The original version ran 4,272 times, exited 0 every time, and mailed a cheerful
"all checks passed" every morning — while querying resources that could never
report availability. Nobody could tell, because "no cancellations today" and
"catastrophically broken" produce identical output.

The fix is the **canary**: before trusting any Lake O'Hara read, the bot reads a
control backcountry zone (`Ottertail Random`) that is reliably open, through the
exact same code path. If the detector reports the canary as full, the run emails
`SELF-CHECK FAILED` and exits non-zero instead of reporting "no availability."
The daily status email does the same, and reports openings as a *measurement*
("0 of 19 nights currently open") rather than as silence.

### 3. Lake O'Hara cancellations do not linger

Measured on 2026-09-15, two real cancellations, both visible on exactly one
check and gone two minutes later:

```
[21:06:58]  0/19 nights open
[21:08:59]  1/19 nights open   <- appeared, alert sent
[21:11:00]  0/19 nights open   <- gone
```

Hence a 30-second poll interval, and hence the next problem.

### 4. GitHub's cron is not a polling interval

GitHub throttles scheduled workflows unpredictably. On this repo a `*/10` cron
actually fired roughly every **4 hours**, and an hourly cron was observed
skipping three consecutive hours outright. Cron frequency cannot be used as
check frequency.

So each run **polls in-process** for just under GitHub's 6-hour job limit
(`POLL_DURATION_MINUTES=350`), a concurrency group serialises runs so the next
one starts the instant the current one ends, and the cron exists only to
(re)start a run. Coverage stays continuous as long as the schedule fires once
every ~6 hours. The cron also deliberately avoids minute 0, the most congested
and most-dropped slot on GitHub's scheduler.

### 4b. Not every failure is a failure

Parks Canada sits behind an Azure WAF that intermittently 403s cloud IP ranges,
GitHub runners included. Treating that as "detector broken" took the bot offline
for three hours on 2026-09-16 and sent a false alarm at 03:26 UTC — one WAF 403
during startup aborted a six-hour run. The canary therefore returns three
states, and the distinction is load-bearing:

| State | Meaning | Response |
|---|---|---|
| `ok` | control zone reads as open | keep polling |
| `broken` | request succeeded, detector says known-open inventory is **full** | abort, email `SELF-CHECK FAILED` |
| `unreachable` | the request itself failed (403, timeout, DNS) | keep polling, re-verify later |

Only `broken` means a cancellation could be missed silently.

---

## The system, in five files

| File | Role |
|---|---|
| `check_availability.py` | The detector and the alerter. Canary → poll loop → window matching → cooldown → email. Standard library only. |
| `send_status.py` | Daily proof-of-life. Canary + live read + how many workflow runs actually fired in the last 24h. |
| `qa_drill.py` | End-to-end verification against live data, including a real labelled test email. Answers the one question unit tests cannot: *would an email actually land?* |
| `test_availability.py` | Pins the API state table, window logic and alert cooldown. Some tests hit the live API; `OfflineTests` does not. |
| `availability_state.json` | Alert cooldown state, committed back by the workflow so a still-open window does not re-alert every 30 seconds. |

Configuration lives in the workflow `env:` blocks, not in the code. Secrets
(`EMAIL_*`) live in GitHub Secrets. There are no credentials in this repo or
its git history, and it must stay that way.

**The repo should stay public.** Continuous polling costs ~24 runner-hours/day,
which is free on a public repo and would exhaust the private free tier in about
three days.

---

## Invariants — do not remove these without reading the above

- **Never detect on `processedAvailability`.** It cannot work for backcountry.
- **Never drop the `restrictionReason` guard.** Out-of-season dates look open.
- **Never delete the canary**, or let a `broken` canary be downgraded to a
  warning. It is the only thing standing between this bot and another silent
  seven months.
- **Never treat `unreachable` as `broken`.** See 4b.
- **Never rely on cron frequency** as the check interval.
- **Never let a run claim health it did not measure.** "No openings" must come
  from a successful read, never from an absence of errors.

## Working agreements

- Changing the detector means running `qa_drill.py` (via the **QA Drill**
  workflow, or locally with `--no-email`) before trusting it. Unit tests alone
  cannot catch an API shape change or a dead email path.
- Rolling to a new season: update `FIRST_NIGHT`/`LAST_NIGHT` in **all three**
  workflows, and re-verify the Gmail app password still works — they are
  revoked whenever the account password changes.
- Prefer measurements over assertions in anything the bot emails. "0 of 19
  nights open" is a measurement; "running normally" is an assertion, and
  assertions are what lied for seven months.
- Keep the standard-library-only constraint. It is why this thing has never
  broken on a dependency.

## Failure log

Worth knowing so it is not repeated:

| When | What happened |
|---|---|
| ~7 months | Bot queried resources that could never report availability, exited 0 daily, emailed "all checks passed." Fixed in `d85f75e`. |
| earlier | Built on `camply`; needed an unmerged PR branch to work at all. Replaced with a direct API client in `1c55c7b`. |
| 2026-09-16 | A single WAF 403 at startup aborted a six-hour run and sent a false "bot broken" alarm at 03:26 UTC. Fixed in `599ab03`. |
| ongoing | GitHub's scheduler fired a `*/10` cron about every 4 hours. Worked around in `43a417f`. |
| 2026-09-15 | Two real cancellations caught, each visible on exactly one check and gone two minutes later. This is why the poll interval is 30s and the date is in the subject line. |
