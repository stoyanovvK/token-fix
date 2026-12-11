# 01 · Run less

> **Symptom:** your usage climbs overnight and on weekends, while you're not even chatting.

## Why it burns

The official docs are blunt about it: **each routine run spends usage**, and *"an hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day."* Pressing **Test** spends usage too, because a test run does the real work.

Most of those runs find nothing new. They still wake a Bot, read the source and write a report.

## The math (plain arithmetic, not a measurement)

| Schedule | Runs per week |
|---|---|
| Every 15 min | **672** |
| Every 30 min | 336 |
| Every hour | 168 |
| 3 times a day | 21 |
| Once a day | 7 |
| Event trigger | only when the event happens |

GrokBot routines can start from an event (a new email, a new pull request, a Slack mention). Per the changelog, routines with event-based triggers *"only run when their event happens, so they don't use credits on scheduled checks."*

## The fix

1. Create a new Bot (or use your main one) and send it [`prompt.txt`](prompt.txt).
2. It lists every routine with its runs in the last 7 days and how many found nothing.
3. It proposes one change per routine: event trigger, fewer set times, a narrower Slack trigger, pause, or merge.
4. You reply `OK`, `OK 1, 3` or `skip`. Nothing changes before that.

## Before → after (example, illustrative)

```
Routine            now              change                   runs/week
inbox-watch        every 15 min     trigger: email from VIP   672 → only on new VIP mail
slack-helper       any message #dev mention @bot only        ~400 → ~20 (est.)
news-digest        every hour       08:00 daily               168 → 7
competitor-check   daily            result unopened 14 days   7 → 0 (paused)
```

The run counts for schedules are arithmetic. The Slack numbers depend on your channel and are estimates.

## How to check it worked

Open **Settings → Usage & billing → Grok Bot usage** and switch to **By source** a week later. Routine usage should be a smaller slice. The routine's own row on the dashboard shows its run count.

## Undo

`undo [routine]` restores the old schedule. Nothing is deleted, only paused.
