# 04 · Scope every task

> **Symptom:** you asked one vague question and the meter jumped. The Bot "researched everything".

## "Just switch to a smaller model"? You can't.

Most usage tips say *use a cheaper model for simple jobs*. In GrokBot that's not a setting. The official FAQ (checked Dec 11, 2026):

- *"There is no model picker."* GrokBot picks the model for each task.
- *"How fast you use your usage depends on the kind of work you give Grok Bot and how much effort each task takes."*

The FAQ on the free trial puts it the same way: usage is *"measured by agent steps and tokens rather than the number of messages you send, so start small, scope tasks tightly."*

So the lever you have is **the size of the task**, not the model.

## The fix: a finish line on every task

```
TASK:      Compare 3 CRM tools for a 5-person team
SCOPE:     only their pricing pages. no reviews, no YouTube
DONE WHEN: one table: price per seat, free tier, 1 limit each
STOP IF:   10 steps or 5 websites → stop, show what you have
OUTPUT:    the table + 2 lines, nothing else
```

Send [`prompt.txt`](prompt.txt) to each Bot you use for research or open-ended work. It makes the 5-line shape a standing rule, plus:

- **Ask once:** all questions in one message.
- **Price tag:** big tasks get a one-line heads-up (size S/M/L + a cheaper way) and wait for `go`.
- **Small first:** the smallest useful version, then "want more?"
- **Fast lane:** `now` or `just do it` skips all of it.

## Before → after (example, illustrative)

```
before: "look into CRMs for us" → 40+ steps, 15 sites, 2-page essay
after:  5-line scope            → ~10 steps, 3 sites, 1 table
```

## How to check it worked

Ask the same kind of question before and after, and watch **Usage limits** in Usage & billing right before and right after. One task won't move the % much on a big plan; do it on a research-heavy task.

## Undo

Tell the Bot: *"Stop scoping tasks, forget that rule."*
