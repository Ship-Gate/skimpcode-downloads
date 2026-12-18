<p align="center">
  <img src="art/cover.webp" alt="Comic book cover. SkimpCode, issue no. 1, free, starring Skimmer: a small hooded figure with glowing cyan eyes leaps between rooftops, trailing a cyan cable to a laptop." width="100%">
</p>

<h3 align="center">SkimpCode brings your coding agents together on Mac.<br>Antigravity, OpenRouter, local agents, Claude Code and Codex are all welcome.</h3>

<p align="center">
  <a href="https://skimpcode.pages.dev/">Visit SkimpCode</a> ·
  <a href="#-page-one">Read the comic</a> ·
  <a href="#night-shift">Night Shift</a> ·
  <a href="#plug-in-the-plan-you-already-have">Use your plan</a> ·
  <a href="#tale-of-the-tape">Benchmark</a> ·
  <a href="#get-it">Get it</a> ·
  <a href="#letters-to-the-editor">FAQ</a>
</p>

> [!NOTE]
> **Skimmer and Night Shift arrive in the next release.** To hear about it, choose **Watch → Custom → Releases** at the top of this page.

## 💥 Page one

<img src="art/page-1.webp" alt="Page one, Tuesday, 2 A.M. A worn-out developer slumps at the desk while Skimmer, a small hooded figure, crouches on the monitor: 'Checkout froze. Again.' A robot sits powered down beside an hourglass: 'Out of turns. Mid-fix.' Skimmer catches glowing coins in a net: 'Where did the tokens go?'" width="100%">

It's 2 a.m. and checkout is frozen. Your agent finds the bug, then runs out of turns halfway through the fix.

- **Trace it.** Ask what calls a function and jump to the line. Your Mac answers from your code, with no model call.
- **See the meter.** Context X-Ray breaks a conversation down into input, output and cache, so you know where the tokens went.

## 💥 Page two

<img src="art/page-2.webp" alt="Page two, Enter Skimmer. Skimmer passes a stack of papers from one robot to the next: 'New agent. Same thread.' Skimmer plugs a glowing cable into a robot: 'Plug in the plan you already have.' Skimmer slices a screen into four with a blade of light: 'Four angles. One bug.'" width="100%">

- **Switch agents, keep the thread.** Start in Antigravity, pass the thread to a model on OpenRouter, then check the fix locally with Ollama. The task, the rules and the failed test go along.
- **Work four at a time.** Split the window into up to four chats and compare fixes side by side.
- **Point at the problem.** Pick a button in the built-in browser and it lands in your prompt.

### Plug in the plan you already have

| You have | What to do | What Skimmer uses |
| --- | --- | --- |
| **Claude subscription** | Sign in to Claude Code | Your Claude plan |
| **ChatGPT subscription** | Sign in to Codex | Your ChatGPT plan |
| **Google account** | Sign in to Antigravity | Your Antigravity plan |
| **API key** | Paste it in Settings | OpenRouter, Google AI or Cerebras, at their prices |
| **None of these** | Install Ollama and a model | Your Mac |

SkimpCode starts the provider's own app on your Mac, where you signed in. It never asks for your password and never reads your login. Skimmer's work counts toward your plan's limits.

Signed in to more than one? Skimmer tries Antigravity, then Claude Code, then Codex.

## 💥 Page three

<img src="art/page-3.webp" alt="Page three, No loose ends. Skimmer draws a glowing circle around one sheet of paper while the rest stay chained and padlocked: 'One file. Nothing else.' Skimmer slams down a giant stamp: 'It checks its own work.' Skimmer and a robot bump fists at dawn: 'Green by sunrise.'" width="100%">

- **Set the boundary.** Limit a chat to the files you choose and protect your tests. Edits outside the line are flagged, and put back where possible.
- **Checked before it's called done.** Skimmer looks over every file it changed and runs the matching tests. If something broke, it gets one more try. If it's still broken, Skimmer tells you.
- **Rewind.** Open the diff behind any turn and undo it.

## Night Shift

Pin “Fix checkout on retry two” in **Settings → Night Shift**, set your wake time and leave SkimpCode open. Overnight builds use Claude Code or Codex. If both are available, one can take over when the other hits a limit.

Project edits stay on a separate local branch. Autopilot can try finished pages on an unlocked, idle Mac. In the morning, open `REPORT.md` to see what’s **Done**, what **Needs you** and what’s **Unfinished**. Review the diff before applying changes.

[See the sample morning report](https://skimpcode.pages.dev/#night)

## Tale of the tape

<img src="art/tape.webp" alt="Comic-style bar chart, what one task costs, shorter is better. Skimmer: $0.006 per task, 7 of 7 passed. Claude Code default: $0.28 per task, 7 of 7 passed. Claude Code Sonnet: $0.12 per task, 7 of 7 passed." width="100%">

We gave each agent the same coding tasks in a fresh repository. Hidden tests decided who passed.

| Agent | Passed | Avg cost per task | Avg time per task | Total tokens |
| --- | --- | --- | --- | --- |
| **Skimmer** | **7 of 7** | **$0.006** | **25 seconds** | **525k** |
| Claude Code, default (Opus 5.5) | 7 of 7 | $0.28 | 37 seconds | 1.86M |
| Claude Code, Sonnet 5.5 | 7 of 7 | $0.12 | 24 seconds | 1.51M |

Cost is what the same tokens would cost at API prices. On a subscription you don't pay it directly, but it shows how fast a task eats into your plan.

**Skimmer used 98% less API-equivalent cost, 72% fewer tokens, and finished 32% faster than Claude Code's default** while passing every hidden test. Skimmer locates relevant files on your Mac for zero tokens, trims startup bloat, and runs local syntax and targeted test checks before calling a turn done. It also passed an 8th unseen task (`autosave`, $0.006) before the baseline account hit its 5-hour quota cap mid-turn.

**Small print:** this is 1 run per task on a small repository (~135 files), so it is noisy until multi-rep runs finish and gains are smaller on repos over 400 files. [Every number and how we got it](benchmarks/RESULTS.md).

## Get it

| | |
| --- | --- |
| **Price** | Free |
| **Needs** | A Mac with Apple silicon |
| **Skimmer** | In the next release |

**[Download SkimpCode 3.0.7 for Mac](https://github.com/Ship-Gate/skimpcode-downloads/releases/latest)**. Skimmer and Night Shift are coming in the next release. To try Skimmer once it ships, follow these steps.

1. Download its ZIP from [Releases](../../releases).
2. Drag the app into **Applications** and open it.
3. Choose **Skimmer**, then ask for something.

## Letters to the editor

**Is it open source?**<br>
No. SkimpCode is free to use, for work too, but the source code is private. This repository holds the comic, the releases and the place to report bugs.

**Does it see my Claude, ChatGPT or Google login?**<br>
No. You sign in to the provider's own app. SkimpCode starts that app and reads its answers.

**Will it use up my plan?**<br>
It uses your plan the way that provider's own app does. When you hit a limit, Skimmer stops and says so. It won't move to another account by itself.

**Where does my code go?**<br>
To the model you choose, and nowhere else by default. With a local model it stays on your Mac. See [Privacy](PRIVACY.md).

**Is this made by Anthropic, OpenAI or Google?**<br>
No. SkimpCode is independent, and none of them endorse or sponsor it. Their names belong to them.

**I found a bug.**<br>
[Open an issue](../../issues/new/choose). Found a security problem? [Report it privately](SECURITY.md).

<p align="center">
  <img src="art/the-end.webp" alt="Skimmer sits on a rooftop at sunrise, holding a cyan cable that winds across the city. 'To be continued on your Mac...'" width="100%">
</p>

<p align="center">
  <a href="PRIVACY.md">Privacy</a> ·
  <a href="SECURITY.md">Security</a>
</p>
