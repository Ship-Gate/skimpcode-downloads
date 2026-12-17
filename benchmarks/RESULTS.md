# Benchmark results

Measured on December 17, 2026, on one Mac with a Claude Pro plan.

## Results

Each cell shows passes, average cost and average time per attempt.

| Task | Skimmer | Claude Code, Opus 5.5 | Claude Code, Sonnet 5.5 |
| --- | --- | --- | --- |
| CSV parser and import route | 3 of 3, $0.14, 32 s | 4 of 4, $0.39, 44 s | 3 of 3, $0.17, 31 s |
| Concurrency limiter | 3 of 3, $0.06, 10 s | 4 of 4, $0.25, 30 s | 3 of 3, $0.05, 9 s |
| Free calendar slots | 3 of 3, $0.06, 9 s | 4 of 4, $0.16, 19 s | 3 of 3, $0.06, 9 s |
| Calculator without eval | 3 of 3, $0.18, 45 s | 4 of 4, $0.28, 41 s | **1 of 3**, $0.16, 39 s |
| Rename a setting everywhere | 3 of 3, $0.09, 19 s | 4 of 4, $0.25, 30 s | 3 of 3, $0.09, 16 s |
| User lookup route | 3 of 3, $0.13, 30 s | 4 of 4, $0.27, 37 s | 3 of 3, $0.13, 29 s |
| **All** | **18 of 18, $0.11, 24 s** | **24 of 24, $0.26, 34 s** | **16 of 18, $0.11, 22 s** |

## How it works

- Every attempt starts from a fresh copy of the same small JavaScript app with about 120 unrelated files around it.
- The agent gets one prompt and may edit files and run the tests it can see.
- When it finishes, hidden tests are added and the whole suite has to pass. The agent never sees them.
- The tests are checked first: they fail on the starting app and pass on a reference answer.
- All three use the same Claude Code app, account and permissions. Opus 5.5 is what Claude Code chose by default. Skimmer chose Sonnet 5.5 for all six tasks.

## What this doesn't show

- **Large projects.** The app is small, and real ones are messier.
- **Certainty.** Three or four attempts per task is few. The gap between 18 and 16 passes could be chance.
- **Other plans.** Skimmer also runs on Codex, Antigravity, API keys and local models. Those aren't measured here.
- **Your bill.** Cost is the API price of the tokens. A subscription counts usage its own way.

One correction: an attempt where Skimmer fixed its own work was first counted at $0.33, because the first half was added twice. The table uses $0.18, worked out from its token counts.
