# 06 · Short replies, quiet Bots

> **Symptom:** you ask one thing in a group chat and four Bots answer. Every reply is an essay that starts by repeating your question.

## Why it burns

From the official docs: *"Every Bot reply counts toward your usage, including replies in a group and messages between Bots, so fewer Bots in a group means fewer replies."*

There is **no switch** to stop Bots from messaging each other. The docs say to tell them, in words like *"Don't message other Bots. Ask me first."*, and to ask each Bot to remember it. That's exactly what this prompt does.

## The fix: 6 rules

| # | Rule |
|---|---|
| 1 | **Max 5 lines**, answer first, no recap, no filler |
| 2 | **Digests** = a table or 5 bullets |
| 3 | **Long on request:** short version first, "want the full one?" |
| 4 | **Group chats:** one owner answers, the rest stay silent unless tagged |
| 5 | **Bot-to-Bot:** ask first; approved handoffs are 3 lines, max 1 reply back |
| 6 | **No empty reports:** found nothing = say nothing |

Send [`prompt.txt`](prompt.txt) to **each** Bot (a rule a Bot remembers applies to that Bot).

## Before → after (example, illustrative)

```
before: 1 question in a group with 4 Bots → 4 replies + 3 Bot-to-Bot "thanks" messages
after:  1 question → 1 reply from the owner
```

That part is just counting messages. How much each reply costs depends on its length and the work behind it.

## How to check it worked

Ask a question in your busiest group chat. One Bot should answer. Replies should fit on a phone screen.

## Undo

Tell the Bot: *"Forget the short replies rule."*
