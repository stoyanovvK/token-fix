# Sources

Every GrokBot mechanic in this repo comes from the official docs or changelog. Checked Dec 11, 2026. GrokBot ships often; if a page changed, open an issue.

| Claim in this repo | Source |
|---|---|
| Each routine run spends usage; an hourly schedule, a short interval or a Slack trigger on a busy channel can use a week of usage in a day; **Test** spends usage | [Skills, routines and automations → Routines and usage](https://docs.grok.com/grok-bot/skills-routines-and-automations) |
| A trigger that fires on every message in a busy channel runs often and spends usage on messages that don't need the Bot | [Routine triggers](https://docs.grok.com/grok-bot/routine-triggers) |
| Routines with event-based triggers only run when their event happens | [Grok Bot changelog](https://grok.com/product/bot/changelog) |
| No model picker; usage depends on the kind of work and the effort each task takes | [FAQ → Can I pick the model?](https://docs.grok.com/grok-bot/faq) |
| Trial credit is measured by agent steps and tokens, not messages; scope tasks tightly | FAQ → Is there a free trial? |
| Every Bot reply counts, including group replies and Bot-to-Bot messages; no switch to stop Bots messaging each other | [Chat and collaboration → Stop Bots from messaging each other](https://docs.grok.com/grok-bot/chat-and-collaboration) |
| Resetting a conversation keeps the Bot's memory, files, routines and settings | [Bots → What resets or deletes memory](https://docs.grok.com/grok-bot/bots) |
| Usage & billing shows Usage limits, Grok Bot usage By Bot or By source, Additional usage and Resets; your Bot can report usage in your private chat | [Settings and notifications → Usage and billing](https://docs.grok.com/grok-bot/settings-and-notifications) |
| Dashboard Routines view shows a routine's run count and cost per run | Changelog, Grok Bot 1.10.2 |
| Images generated with Grok Imagine count toward Grok Bot usage | Changelog, Grok Bot 1.0.3 |
| Spending caps, and that a cap doesn't stop a Bot mid-run | FAQ → How do I stop charges after my weekly usage runs out? |
| Usage limit reset brings weekly usage to 0%, offered only at the limit | Settings and notifications → Use a usage limit reset |

## Not from the docs

- **"A long chat carries more input into every reply."** This is how chat models generally work, not a GrokBot doc claim. Fix 03 is built on it.
- **Runs per week** (672, 168, 21, 7) are arithmetic.
- **Before/after examples** in each fix folder are illustrative, not measurements.
- **Prompts** are by @vartekxx, built from the Clearhead, Saver, Cutter and Burn Rate GrokBots.
