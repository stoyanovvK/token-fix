# 02 · Batch small jobs

> **Symptom:** dozens of tiny runs a day ("tag this", "add to sheet", "remind me"), each one a separate wake-up.

## Why it burns

Every run is a full wake-up: the Bot starts, loads its instructions, reads the source and replies. For a one-line job, that overhead is most of the cost. Ten small jobs that each read the same inbox read it ten times.

## The fix

One queue file, three batch times a day.

- Non-urgent jobs go to `/batch/queue.md` on your Bots' shared computer, one line each.
- At set times (default 09:00, 13:00, 17:00) the queue runs: **each source is read once, each Bot is woken once** with its whole list.
- Anything you mark **"now"** skips the queue.

Send [`prompt.txt`](prompt.txt) to your main Bot. It shows what it would batch and waits for your OK.

## Before → after (example, illustrative)

```
before: 14 small jobs → 14 wake-ups → inbox read 9 times
after:  14 small jobs → 3 batch runs → inbox read 3 times
```

How much that saves depends on how heavy each wake-up is in your setup. The weekly audit ([07](../07-weekly-audit/)) shows you the real change.

## How to check it worked

Ask your Bot: *"How many runs did my routines make this week vs last week?"* Fewer runs, same jobs done = it worked.

## Undo

`undo [routine]` restores any merged routine. Delete `/batch/queue.md` only if you want to stop batching entirely; the Bot never deletes it.
