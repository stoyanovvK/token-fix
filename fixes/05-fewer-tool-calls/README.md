# 05 · Fewer tool calls

> **Symptom:** a simple task turns into the Bot clicking through ten websites, retrying the same thing, or looping.

## Why it burns

A GrokBot doesn't just answer, it *works*: opens sites, reads files, calls apps, runs commands. Every one of those steps is work, and the docs describe usage as *"agent steps and tokens"*, not messages. Clicking through a website page by page is many steps; one call to a connected app is usually one.

Two other quiet leaks:
- **Retries and loops.** A step that fails and gets retried forever.
- **Images.** Per the changelog, images a Bot generates with Grok Imagine count toward your GrokBot usage.

## The fix: 8 rules

| # | Rule |
|---|---|
| 1 | **Connectors first.** Gmail, Calendar, Drive, Slack, GitHub, RSS before the browser |
| 2 | **Read once.** No reopening the same doc in one task; save a 10-line summary for later |
| 3 | **One call, many items.** Fetch the list once, search once with a good query |
| 4 | **Only what's new** since the last run |
| 5 | **Retry cap:** 2, then stop and say why |
| 6 | **Stuck stop:** no progress in 10 min → stop |
| 7 | **One image** unless you ask for more |
| 8 | **No helpers** for a task the Bot can finish in a few steps |

Send [`prompt.txt`](prompt.txt) to every Bot that browses, researches or runs routines.

## Before → after (example, illustrative)

```
before: check 20 newsletters → open each site in the browser, page by page
after:  check 20 newsletters → one RSS connector call, new items only
```

## How to check it worked

Open the Bot's chat after a routine run and look at the steps it took. Fewer site visits and no repeated retries = it's working.

## Undo

Tell the Bot: *"Forget the tool diet rule."*
