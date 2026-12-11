# GrokBot token fix · cheat sheet

Three rules cover almost everything: **wake less · read less · do less.**

## Wake less

| Leak | Fix | # |
|---|---|---|
| Routine every 15 min (672 runs/week) | Event trigger, or 2-3 set times a day | [01](fixes/01-run-less/) |
| Slack trigger on any message | A mention or one phrase, in one channel | [01](fixes/01-run-less/) |
| Routine nobody reads | Pause it | [01](fixes/01-run-less/) |
| Two routines doing one job | One owner | [01](fixes/01-run-less/) |
| Pressing **Test** to "just check" | A test run is a real run. Test once, on purpose | [01](fixes/01-run-less/) |
| Many tiny jobs, each its own run | One queue, 3 batch runs a day | [02](fixes/02-batch/) |

## Read less

| Leak | Fix | # |
|---|---|---|
| Chat with 40+ messages | 20-line handoff note + fresh chat | [03](fixes/03-short-context/) |
| Big doc reread every task | 10-line cheat sheet | [03](fixes/03-short-context/) |
| Routine rereads everything | Only items since the last run | [03](fixes/03-short-context/) |
| Same file opened twice in one task | Read once | [05](fixes/05-fewer-tool-calls/) |

## Do less

| Leak | Fix | # |
|---|---|---|
| "Look into X" with no end | TASK · SCOPE · DONE WHEN · STOP IF · OUTPUT | [04](fixes/04-scope-every-task/) |
| Questions asked one by one | All questions in one message | [04](fixes/04-scope-every-task/) |
| Big task started blind | One-line price tag, wait for "go" | [04](fixes/04-scope-every-task/) |
| Browser instead of a connector | Connectors first, browser last | [05](fixes/05-fewer-tool-calls/) |
| Retries and loops | Max 2 retries, stop after 10 min stuck | [05](fixes/05-fewer-tool-calls/) |
| 4 images when you needed 1 | One image unless asked | [05](fixes/05-fewer-tool-calls/) |
| Essay replies with a recap | Max 5 lines, answer first | [06](fixes/06-short-replies/) |
| 4 Bots answer one group question | One owner answers | [06](fixes/06-short-replies/) |
| Bots thanking each other | "Don't message other Bots. Ask me first." | [06](fixes/06-short-replies/) |
| "Nothing new today" reports | Found nothing = say nothing | [06](fixes/06-short-replies/) |

## Every week

Check **Settings → Usage & billing → Grok Bot usage**, By Bot and By source. Or let [07 · Weekly audit](fixes/07-weekly-audit/) do it in 6 lines.

## Not a fix

"Switch to a smaller model." GrokBot has no model picker (official FAQ). Cut the work instead.
