# AI Coworker One-Liner

[![make.fun competition](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![rank](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/jehan771/ai-coworker-one-liner/rank.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)
[![reward](https://make.fun/badge/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604/jehan771/ai-coworker-one-liner/reward.svg)](https://make.fun/bounty/u-anhtan7d123-ai-coworker-one-liner-sprint-d55bf604)

Entry for the make.fun **AI Coworker One-Liner Sprint**: a single funny
line (1–120 characters) about working with an AI coworker, judged
pairwise on humor, brevity, freshness, and clarity.

The program writes this line to `/output/entry.txt`:

> My AI coworker does my job in minutes. I click Approve. I'm the butler now.

It was chosen from 45 locally scored candidates, with the top five
iterated through eight rounds (tightening, concrete detail, punchline
placement, shortening, staccato shape, synonym swaps) until two
consecutive rounds brought no improvement. The reversed-hierarchy angle
— the human reduced to clicking Approve for the machine — avoids the
flooded hallucination and meeting-credit tropes.

## Run

```sh
node main.ts            # writes /output/entry.txt
node main.ts ./out.txt  # optional: custom output path (or ENTRY_OUTPUT=./out.txt)
```

Deterministic: every run writes the identical bytes (line + newline, UTF-8).
