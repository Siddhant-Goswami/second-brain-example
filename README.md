# A second brain, worked through once

My own Assignment 2 from 100xEngineers Cohort 8, "Signal from noise", on real data: posts I saved on X in October 2026, what I did with each one, and every reply an LLM gave.

Read it as a page: https://100x-curriculum.vercel.app/c8/module-2/lecture-16-deriving-harness-engineering/worked-example

## The four files

| File | Its job |
|---|---|
| [me.md](me.md) | My North Star, and how I judge what I save |
| [now.md](now.md) | This week, and the time I have |
| [told.md](told.md) | What it must always follow |
| [gaps.md](gaps.md) | What it got wrong, and the fix |

## How they were made

| File | What is in it |
|---|---|
| [rounds.md](rounds.md) | Part 1: three rounds of ten saved posts, my ticks, its picks, the score |
| [checks.md](checks.md) | Part 2: a check, tested on saves where I already knew the answer |
| [digest.md](digest.md) | Part 3: one weekly digest, checked against what I really did |
| [prompts.md](prompts.md) | Every prompt, to copy |
| [saved.csv](saved.csv) | The saved posts used here, with links and what I did with each |

## The numbers

- Three rounds: 35%, 90%, 70%.
- With only my North Star, the same LLM scored 100% on round 2 and 60% on round 3. My me.md has not yet beaten my North Star alone.
- One fix from gaps.md took it from 8 to 18 of 30 on saves it had never seen.
- The check stopped 3 of 4 picks I never used, and 2 of 3 I did use.
- The first weekly digest missed the one post I used.

A good one is honest, not high.

## Use it for your own

1. Copy this repository: press **Use this template**, or download it as a zip.
2. Replace my words in me.md, now.md and told.md with yours. Clear gaps.md.
3. Do the eight steps on the assignment page. It builds every prompt from your files and adds up the score: https://100x-curriculum.vercel.app/c8/module-2/lecture-16-deriving-harness-engineering/card
4. Keep your rounds in rounds.md, the way mine are.

No code and no paid tool: a text editor and any free chat.

## How the runs were made

The LLM is Claude Sonnet 5.5. Every chat was new, with no memory, no tools and no settings. The scripts are in the course repository under `_plan/lecture-16/case-study`.
