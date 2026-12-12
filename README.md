# A second brain, worked through once

My own Assignment 2 from 100xEngineers Cohort 8, "Signal from noise", on real data: 109 posts I saved on X, checked against what I went on to teach, and every reply an LLM gave.

The question: could a second brain have picked my lectures before I gave them?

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
| [used.md](used.md) | What "used" means: the 14 saved posts I went on to teach, each with the session, the dates and the words from the notes |
| [rounds.md](rounds.md) | Part 1: three rounds of ten saved posts, its picks, the score |
| [checks.md](checks.md) | Part 2: a check and a fix, tested on saves where I already knew the answer |
| [digest.md](digest.md) | Part 3: one weekly digest, checked against what I really did |
| [prompts.md](prompts.md) | Every prompt, to copy |
| [saved.csv](saved.csv) | All 109 saved posts, with links and what became of each |

## The numbers

- 14 of 109 saved posts carried an idea I taught later. From memory I had ticked only 4 of those as used.
- Three rounds: 0%, 25%, 95%.
- With only my North Star, the same LLM scored 50% on round 2, better than my me.md, and between 40% and 90% on round 3.
- One fix from gaps.md: -1 to 9 of 20 on the saves it came from, 0 of 10 before and after on new ones.
- The second chat said yes to every pick in the tests, the wrong one too.
- The first weekly digest found one of the two posts I went on to teach.

A good one is honest, not high.

## Use it for your own

1. Copy this repository: press **Use this template**, or download it as a zip.
2. Replace my words in me.md, now.md and told.md with yours. Clear gaps.md.
3. Decide what "used" means for you, with a test that leaves a trace. See [used.md](used.md).
4. Do the eight steps on the assignment page. It builds every prompt from your files and adds up the score: https://100x-curriculum.vercel.app/c8/module-2/lecture-16-deriving-harness-engineering/card
5. Keep your rounds in rounds.md, the way mine are.

No code and no paid tool: a text editor and any free chat.

## How the runs were made

The LLM is Claude Sonnet 5.5. Every chat was new, with no memory, no tools and no settings. Matching posts to sessions was done by an LLM in two passes, then reviewed by hand; a rule then checked that every quote is in the notes word for word and that every post is older than its session. The scripts are in the course repository under `_plan/lecture-16/case-study`.
