<p align="center">
  <img src="art/cover.webp" alt="Comic book cover. SkimpCode, issue no. 1, free, starring Skimmer: a small hooded figure with glowing cyan eyes leaps between rooftops, trailing a cyan cable to a laptop." width="100%">
</p>

<h3 align="center">Skimmer is a coding agent for your Mac.<br>It runs on the AI subscription you already pay for.</h3>

<p align="center">
  <a href="#-page-one">Read the comic</a> ·
  <a href="#plug-in-the-plan-you-already-have">Use your plan</a> ·
  <a href="#tale-of-the-tape">Benchmark</a> ·
  <a href="#get-it">Get it</a> ·
  <a href="#letters-to-the-editor">FAQ</a>
</p>

> [!NOTE]
> **Skimmer arrives in the next release.** To hear about it, choose **Watch → Custom → Releases** at the top of this page.

## 💥 Page one

<img src="art/page-1.webp" alt="Page one, Tuesday, 2 A.M. A worn-out developer slumps at the desk while Skimmer, a small hooded figure, crouches on the monitor: 'Checkout froze. Again.' A robot sits powered down beside an hourglass: 'Out of turns. Mid-fix.' Skimmer catches glowing coins in a net: 'Where did the tokens go?'" width="100%">

It's 2 a.m. and checkout is frozen. Your agent finds the bug, then runs out of turns halfway through the fix.

- **Trace it.** Ask what calls a function and jump to the line. Your Mac answers from your code, with no model call.
- **See the meter.** Context X-Ray breaks a conversation down into input, output and cache, so you know where the tokens went.

## 💥 Page two

<img src="art/page-2.webp" alt="Page two, Enter Skimmer. Skimmer passes a stack of papers from one robot to the next: 'New agent. Same thread.' Skimmer plugs a glowing cable into a robot: 'Plug in the plan you already have.' Skimmer slices a screen into four with a blade of light: 'Four angles. One bug.'" width="100%">

- **Switch agents, keep the thread.** Start in Claude Code, finish in Codex. The task, the rules and the failed test go along.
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

## Tale of the tape

<img src="art/tape.webp" alt="Comic-style bar chart, what one task costs, shorter is better. Skimmer: 11 cents, 18 of 18 passed. Claude Code with its default model: 26 cents, 24 of 24 passed. Claude Code with a smaller model: 11 cents, 16 of 18 passed." width="100%">

We gave each agent the same six coding tasks. Hidden tests decided who passed.

| Agent | Passed | Cost per task | Time per task |
| --- | --- | --- | --- |
| **Skimmer** on a Claude plan | 18 of 18 | $0.11 | 24 seconds |
| Claude Code, default model (Opus 5.5) | 24 of 24 | $0.26 | 34 seconds |
| Claude Code, smaller model (Sonnet 5.5) | 16 of 18 | $0.11 | 22 seconds |

Cost is what the same tokens would cost at API prices. On a subscription you don't pay it, but it shows how fast a task eats into your plan.

**Skimmer used 59% less than Claude Code's default and passed everything.** Most of that comes from picking a smaller model for small jobs. Claude Code on that same smaller model cost the same, but failed the calculator task twice. Skimmer passed it all three times, once after its own check sent the work back.

**Small print:** these are six small tasks, so 18 against 16 could be luck. We have measured Skimmer on Claude only, not yet on Codex or Antigravity. [Every number and how we got it](benchmarks/RESULTS.md).

## Get it

| | |
| --- | --- |
| **Price** | Free |
| **Needs** | A Mac with Apple silicon |
| **Skimmer** | In the next release |

**Skimmer isn't in the current download, version 3.0.7.** Once the next release is out:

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
  <a href="SECURITY.md">Security</a> ·
  <a href="CONTRIBUTING.md">Helping out</a><br>
  Free to use, not open source. All rights reserved.
</p>
