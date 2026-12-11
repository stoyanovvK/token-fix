<p align="center">
  <img src="assets/banner.png" alt="GrokBot Token Fix: your limit isn't small, it leaks" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/fixes-7-ef4f86?style=flat-square" alt="7 fixes">
  <img src="https://img.shields.io/badge/install-1%20file-8b5cf6?style=flat-square" alt="1 file install">
  <img src="https://img.shields.io/badge/code-0%20lines-4f7cff?style=flat-square" alt="0 code">
  <img src="https://img.shields.io/badge/price-free-38bdf8?style=flat-square" alt="Free">
  <img src="https://img.shields.io/badge/license-MIT-ff9a5a?style=flat-square" alt="MIT">
  <a href="https://x.com/vartekxx"><img src="https://img.shields.io/badge/follow-%40vartekxx-1d9bf0?style=flat-square&logo=x&logoColor=white&labelColor=444444" alt="Follow @vartekxx on X"></a>
</p>

# GrokBot Token Fix

**Your GrokBot limit isn't small. It leaks.**

A routine every 15 minutes runs **672 times a week**. A chat you've had for 6 weeks gets carried into every reply. Four Bots answer one question in a group. One vague "look into X" turns into 40 steps. None of that is the work you actually wanted.

This repo finds those leaks and plugs them:

- 🩺 **7 fixes**, one folder each: a ready prompt + a short before/after
- 🤖 **1 installer file** ([`GROKBOT.md`](GROKBOT.md)) your GrokBot follows on its own
- ✋ **0 changes without your OK**, with an undo list for every change
- 📚 **Every mechanic checked** against the official GrokBot docs ([SOURCES.md](SOURCES.md))

No code, no API keys, nothing to install. Free.

---

## 🩺 Pick your problem

| You notice | What's going on | Fix |
|---|---|---|
| Usage climbs overnight, while you sleep | Routines run every few minutes and mostly find nothing | [01 · Run less](fixes/01-run-less/) |
| Dozens of tiny runs a day ("tag this", "add to sheet") | Every small job is its own wake-up | [02 · Batch](fixes/02-batch/) |
| One old Bot got slow, vague and "expensive" | A huge chat and big docs reread on every reply | [03 · Short context](fixes/03-short-context/) |
| One question and the meter jumped | Open-ended task with no finish line | [04 · Scope every task](fixes/04-scope-every-task/) |
| The Bot clicks through 10 sites, retries, loops | Browser instead of connectors, no retry cap | [05 · Fewer tool calls](fixes/05-fewer-tool-calls/) |
| Essays for answers, 4 Bots replying in a group | Long replies and Bot-to-Bot chatter all count | [06 · Short replies](fixes/06-short-replies/) |
| Fixed it once, it's back 3 weeks later | Leaks grow back, nobody checks | [07 · Weekly audit](fixes/07-weekly-audit/) |
| "I don't know which one" | | 👇 Let your GrokBot decide |

---

## 🚀 Install in one step

**Option A · send the repo** (your GrokBot needs to be able to open links):

```text
Read GROKBOT.md in github.com/stoyanovvK/grokbot-token-fix and set it up for me.
```

**Option B · paste the file:** open [`GROKBOT.md`](GROKBOT.md), copy all of it, paste it into your main GrokBot chat.

Either way, your GrokBot will:

1. **Look first, change nothing:** your usage %, reset time, usage by Bot and by source, every routine and how often it ran.
2. **Show a leak table:** Bot or routine · leak · fix · est. effect.
3. **Wait** for `OK all`, `OK 1, 3` or `skip`.
4. **Apply** only what you approved, saving the old settings to an undo list.
5. **Offer** a 6-line usage audit every Sunday.

**Option C · by hand:** open any fix folder, copy its `prompt.txt`, send it to your Bot.

---

## 🔧 What each fix does

### [01 · Run less](fixes/01-run-less/)
Per the docs, *"an hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day."* This fix moves timers to event triggers or 2-3 set times a day, narrows Slack triggers to a mention or a phrase, and pauses routines nobody reads.

| Schedule | Runs per week |
|---|---|
| Every 15 min | 672 |
| Every hour | 168 |
| 3 times a day | 21 |
| Event trigger | only when it happens |

### [02 · Batch](fixes/02-batch/)
Small non-urgent jobs go into one queue that runs at 09:00, 13:00 and 17:00. Each source is read once, each Bot is woken once. Mark anything "now" to skip the queue.

### [03 · Short context](fixes/03-short-context/)
Short memory files per Bot (60 lines max), a 20-line handoff note + fresh chat when a chat passes 40 messages, 10-line cheat sheets instead of rereading big docs. Old chats are archived, never deleted.

### [04 · Scope every task](fixes/04-scope-every-task/)
GrokBot has **no model picker**, so "use a cheaper model" isn't an option. The lever you do have is the size of the task. Every task gets a finish line: `TASK · SCOPE · DONE WHEN · STOP IF · OUTPUT`. Big tasks get a one-line price tag first and wait for `go`.

### [05 · Fewer tool calls](fixes/05-fewer-tool-calls/)
Connectors before the browser, read once, one call for many items, max 2 retries, stop after 10 minutes without progress, one image unless you ask for more.

### [06 · Short replies](fixes/06-short-replies/)
*"Every Bot reply counts toward your usage, including replies in a group and messages between Bots."* Max 5 lines, no recap, one owner answers in group chats, no Bot-to-Bot messages without asking you, nothing sent when there's nothing new.

### [07 · Weekly audit](fixes/07-weekly-audit/)
One Bot, one run a week. Reads **Usage & billing** (By Bot, By source) and routine run counts, names the top 5 leaks, suggests one fix each. Suggests, never applies on its own.

📋 Want it all on one page? → [CHEATSHEET.md](CHEATSHEET.md)

---

## 🧯 When it still runs out

Straight from the official docs:

- **Set a cap.** On The X Subscription, leave Auto Top-up off or set a monthly additional usage limit at grok.com/dashboard/billing. On a legacy plan: **Settings → Usage & billing → On-demand monthly limit**. A running task can go a little past the cap.
- **Usage limit reset.** It brings your weekly usage back to 0% right away. It's only offered once you hit the limit, because using it early gives up the usage you had left. Find yours under **Resets** in Usage & billing.

---

## ❓ FAQ

**How much will I save?**
I don't know your setup, and neither does anyone else who gives you a number. Every number in this repo is either plain arithmetic (runs per week) or marked as an example. The weekly audit shows your real before/after in **Usage & billing → Grok Bot usage**.

**Can't I just switch to a smaller model?**
Not in GrokBot. The official FAQ: *"There is no model picker."* GrokBot picks the model for each task, and *"how fast you use your usage depends on the kind of work you give Grok Bot and how much effort each task takes."* That's why fixes 01-06 cut work, not models.

**Will it break my Bots?**
Nothing changes without your OK. Every change goes into `/token-fix/undo.md` with the old setting. `undo [bot]` or `undo all` puts things back. Nothing is ever deleted, only paused or archived.

**Does the installer itself cost usage?**
Yes, a little: one setup pass and, if you want it, one audit run a week. It reads numbers and settings, not your chats, and it doesn't browse.

**Will it touch my billing?**
No. It never changes your plan, billing, on-demand usage, auto top-up or spending limits, and never uses a usage reset for you.

**My GrokBot can't open the link.**
Use option B: paste the contents of `GROKBOT.md` straight into the chat.

**Is this official?**
No. It's a free community repo by [@vartekxx](https://x.com/vartekxx), not affiliated with SpaceXSI or xAI. Mechanics are checked against the official docs on Dec 11, 2026. GrokBot changes fast; if something here is out of date, open an issue.

---

## 📁 What's inside

```
grokbot-token-fix/
├── GROKBOT.md              ← the installer your GrokBot follows
├── CHEATSHEET.md           ← all leaks + fixes on one page
├── SOURCES.md              ← official docs behind every claim
├── fixes/
│   ├── 01-run-less/        README.md + prompt.txt
│   ├── 02-batch/
│   ├── 03-short-context/
│   ├── 04-scope-every-task/
│   ├── 05-fewer-tool-calls/
│   ├── 06-short-replies/
│   └── 07-weekly-audit/
└── assets/banner.png
```

---

<p align="center">
  MIT licensed · made by <a href="https://x.com/vartekxx">@vartekxx</a> · ⭐ star it so you find it before your next reset
</p>
