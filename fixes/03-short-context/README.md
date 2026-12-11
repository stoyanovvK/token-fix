# 03 · Keep context short

> **Symptom:** one Bot you've talked to for weeks. Its answers got slower, vaguer, and your meter moves faster when you use it.

## Why it burns

This one is how chat models work in general, not a GrokBot-specific rule: each reply is written with the conversation so far as context. A 200-message chat sends far more input into every reply than a fresh chat does. Same with a 30-page brand guide the Bot rereads on every task.

Long context also makes Bots forget the important bits, so you repeat yourself, and that costs usage again.

## The fix

| Move | What it does |
|---|---|
| **Memory files** | `/memory/shared.md` + `/memory/[bot].md`, max 60 lines: FACTS · DECISIONS · OPEN TASKS · DON'T REPEAT |
| **Fresh start** | 40+ messages or drifting answers → 20-line handoff note → fresh chat that loads it. Old chat archived, not deleted |
| **Cheat sheets** | A doc read on most tasks becomes 10 lines. The full doc opens only when the sheet can't answer |
| **Only what's new** | Routines process only items since their last run |

Send [`prompt.txt`](prompt.txt) to your main Bot. It measures first and asks before the first fresh start.

> Good to know (official docs): when you reset a conversation, the Bot's **memory, files, routines and settings are kept**. Only the chat history starts over.

## Before → after (example, illustrative)

```
Atlas: 212-message chat → 20-line handoff note + fresh chat
Brand guide: 30 pages reread every task → 10-line cheat sheet
```

## How to check it worked

- Ask the Bot 3 questions about you and its job. If it answers from its file, the memory works.
- A week later, compare that Bot's slice in **Usage & billing → Grok Bot usage → By Bot**.

## Undo

`undo [bot]` restores its old setup. Old chats stay archived and readable.

Built from the Clearhead and Recall prompts by @vartekxx.
