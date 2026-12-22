# Mac mini M5 Pro build speeds on Codemagic (December 2026)

Build times for Mac mini M5 Pro on Codemagic, measured on the same three open-source projects, with the same method, as the
[November 2026 Apple silicon benchmark](../2026-11-apple-silicon). Raw numbers: [`data/runs.csv`](data/runs.csv).

Apps: [XcodeBenchmark](apps/xcodebenchmark.md), [Signal iOS](apps/signal-ios.md), [Expensify](apps/expensify.md).

## Layout

| Path | Contents |
|---|---|
| [`METHOD.md`](METHOD.md) | Method v1: what is timed, how builds run, how to read the results |
| `apps/` | For each app: upstream repo, exact commit, what we changed, how to reproduce the checkout |
| `workflows/` | `codemagic.yaml` per app with one workflow, `<app>-m5-pro` |
| `data/runs.csv` | One row per measured build |
| `tools/` | `summarize.py` prints median, fastest and slowest per app |

## Results

| App | Median | Fastest | Slowest |
|---|---|---|---|
| XcodeBenchmark | 99 s | 96 s | 103 s |
| Signal iOS | 71 s | 70 s | 81 s |
| Expensify | 242 s | 233 s | 268 s |

Median of 5 runs per app. Run `python3 tools/summarize.py` to reproduce.

## Machine

| Machine | Cores available to the build | Memory |
|---|---|---|
| Mac mini M5 Pro | 17 | 32 GB |

Confirm the chip in the "Environment info" step of each build log.

## How to run

1. Check out an app at the pinned commit and add the workflow file as `codemagic.yaml` (see `apps/`).
2. Add the repo in Codemagic.
3. Start the `<app>-m5-pro` workflow.
4. After each build, copy the values from the "Stop sampler and summarize" step into `data/runs.csv`
   (`BUILD_SECONDS` is the headline number).
5. Run `python3 tools/summarize.py`.

## Notes

- Five runs per app is a small sample: use the median and treat the fastest run as a best case.
- Expensify is pinned to a commit that builds with Xcode 26.6, not the latest `main`.
- Measured on 22 December 2026; the other machines were measured on 23 and 24 November 2026.
