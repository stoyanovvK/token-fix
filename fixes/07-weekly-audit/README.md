# 07 · Weekly audit Bot

> **Symptom:** you fixed things once, and three weeks later the limit runs out early again. Leaks grow back.

## Why you need it

New routines get added. Chats get long again. A Bot starts browsing instead of using a connector. Nobody notices until the meter says 100%.

GrokBot already gives you the raw numbers, you just don't look at them every week:

- **Settings → Usage & billing → Usage limits**: how much of the week is used and when it resets.
- **Grok Bot usage**, charted **By Bot** or **By source**.
- Your Bot can tell you your plan and usage **in your private chat with it** (only the owner can ask).
- The dashboard's **Routines** view shows a routine's run count and cost per run (changelog, Grok Bot 1.10.2).

Audit reads those once a week and turns them into 6 lines.

## What you get every week (example output, made-up numbers)

```
Week: 71% used · resets Sun · on-demand: no
Top: news-digest 18% · Atlas 14% · slack-helper 11%
Leaks: news-digest runs hourly · Atlas chat 190 msgs
Fix: 1 news-digest → 08:00 daily (01) · 2 Atlas fresh start (03)
Trend: 84% → 71% vs last week
Reply "OK 1", "OK all" or "skip".
```

## Setup

1. Create a new Bot named **Audit**.
2. Send [`prompt.txt`](prompt.txt) as its first message. Replace `[Sunday 18:00]` with your time.
3. It creates one weekly routine and runs the first audit right away.

## Its own cost

One run a week, numbers and settings only, no browsing, 6 lines. It does spend some usage, like any run. If its own line ever shows up near the top, tell it `audit monthly`.

## Commands

| You type | Audit does |
|---|---|
| `audit now` | Runs the audit right away |
| `OK 1` / `OK all` / `skip` | Applies fix 1 / all fixes / nothing |
| `undo [bot or routine]` | Restores old settings |
| `audit monthly` | Moves itself to once a month |

## Rules it keeps

Suggests, doesn't change. Never deletes. Never touches billing, on-demand usage, auto top-up or your plan, and never uses a usage limit reset for you.
