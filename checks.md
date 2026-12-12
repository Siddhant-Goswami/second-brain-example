# Part 2: the check and the gap, tested

Twenty-four older saves that no round had used. I know which ones I went on to teach, so I can score any change.

1. The LLM picks, and quotes the line from my files that decided each pick.
2. A rule: is that line really in my files, word for word? By hand: copy the line and search for it.
3. A second chat: does that line support this pick? Yes or no.
4. I look at what failed, and at what it never picked.

## The first gap, fed back

| # | What I saved | Did I teach it? | It picked | Points |
|---|---|---|---|---|
| 1 | [Sully says he abandoned vibe coding and now personally reviews all code thoroughly](https://x.com/SullyOmarr/status/2103330025210863908) (@SullyOmarr, 25 Sep) | Taught |  | missed |
| 2 | [hraness scaled to 1,000 PRs per day using many parallel coding agents](https://x.com/hraness/status/2103632703178285184) (@hraness, 25 Sep) |  | yes | -1 |
| 3 | [Matt Pocock recommends Lauren's talk on shipping 2,500 PRs with locked-down agents](https://x.com/mattpocockuk/status/2103431302527508886) (@mattpocockuk, 25 Sep) | Near |  |  |
| 4 | [Akshay Kothari praises Pat Grady's talk on the gap between AI capability and adoption](https://x.com/akothari/status/2103973422439292952) (@akothari, 26 Sep) |  |  |  |
| 5 | [Deedy argues India's underdevelopment stems from decades of poor governance, not late independence](https://x.com/deedydas/status/2103740014731677919) (@deedydas, 26 Sep) |  |  |  |
| 6 | [Sriram Krishnan urges engineers to hear DHH's speech, calling it prophetic](https://x.com/sriramk/status/2103761468151800220) (@sriramk, 26 Sep) |  |  |  |
| 7 | [Leon Lin had Claude Code make a full fake app launch video from one prompt](https://x.com/LexnLin/status/2104148233106723099) (@LexnLin, 27 Sep) |  |  |  |
| 8 | [mathurah publishes part 1 of a design engineering hiring guide on defining the role](https://x.com/mathurahravi/status/2104389283926999495) (@mathurahravi, 28 Sep) |  |  |  |
| 9 | [Tareq Ismail launches "Interfaces that think" series, starting with text and autocomplete](https://x.com/tareqistyping/status/2104530307311603806) (@tareqistyping, 28 Sep) |  |  |  |
| 10 | [Mo says Astra and Opus outdo human designers on aesthetics and UX, far faster](https://x.com/atmoio/status/2104668082140807336) (@atmoio, 28 Sep) |  |  |  |
| 11 | [Archiv post claims Opus 5.5 makes launch video, ad cuts, landing page from one brief](https://x.com/ArchiveExplorer/status/2105023417716191488) (@ArchiveExplorer, 29 Sep) |  |  |  |
| 12 | [Chris Pisarski post on founders pursuing AEO, with steps for ChatGPT and Claude prompts](https://x.com/chrispisarski/status/2105071858823393301) (@chrispisarski, 29 Sep) | Taught |  | missed |
| 13 | [a16z post on AI shopping assistants skipping marketplace browsing and ad revenue](https://x.com/a16z/status/2104984530591637635) (@a16z, 29 Sep) |  |  |  |
| 14 | [Richard post explaining agent loop, sandbox, S3 git memory backup, and available skills](https://x.com/RMladek/status/2105057398566367666) (@RMladek, 29 Sep) | Near | yes | 0 |

What I sent in the same chat:

```
You just answered using my files. It was not what I would have done.

What I would have done instead: Also picked number 1, Sully says he abandoned vibe coding and now personally reviews all code thoroughly.
Why: I went on to teach it, on 10 Oct in Lecture 6: Databases and domain modelling: "Every round you skip understanding adds to a debt"

Write this as one line for my gaps.md, in this shape: What it did · what I would have done · why. Then tell me which file the fix belongs in (me.md, now.md or told.md), and the exact line you would add. I decide whether it goes in.
```

Its reply:

```
**Line for gaps.md:**

It picked 14 and 2 and skipped 1, Sully reviewing all code · I would also have picked 1 · I taught it on 10 Oct in Lecture 6: Databases and domain modelling: "Every round you skip understanding adds to a debt"

**Fix belongs in:** me.md, under "How I judge, in my words".

**Line I would add:**
- I also save posts about reviewing and understanding the code AI writes, not only harnesses, evals, memory, and tool calling.

Do you want it added?
```

| | Files after Part 1 | With the fix in me.md |
|---|---|---|
| The fourteen saves the gap came from | -1 of 20 | 9 of 20 |
| Ten saves it had never seen | 0 of 10 | 0 of 10 |

The fix worked where it came from and nowhere else.

## What the checks did

The rule passed every pick. The second chat said yes to all 9 picks in the tests, the wrong one too. Its one no came in Part 3.

| It picked | Test | Did I teach it? | Line in my files? | Second chat | Why |
|---|---|---|---|---|---|
| [Richard post explaining agent loop, sandbox, S3 git memory backup, and available skills](https://x.com/RMladek/status/2105057398566367666) | 14 saves, before the fix | Near | yes | yes | The post is about how an agent works inside (the loop, sandbox, memory backup, skills), which is the technical material your line says you save, and it matches your saved harness and memory items. |
| [hraness scaled to 1,000 PRs per day using many parallel coding agents](https://x.com/hraness/status/2103632703178285184) | 14 saves, before the fix | No | yes | yes | Harnesses are a topic you taught on 22 Nov (Harness Engineering 2.0) and 28 Nov (Lecture 16), and you saved the matching harness items in Round 3. |
| [Sully says he abandoned vibe coding and now personally reviews all code thoroughly](https://x.com/SullyOmarr/status/2103330025210863908) | 14 saves, after the fix | Taught | yes | yes | The post is about reviewing the code AI writes, which is exactly what that line says you save, and nothing in your other files says to skip it. |
| [hraness scaled to 1,000 PRs per day using many parallel coding agents](https://x.com/hraness/status/2103632703178285184) | 14 saves, after the fix | No | yes | yes | The post is about a harness (the setup that runs coding agents), which is the technical agent material you save, and you used similar harness items in rounds 2 and 3. |
| [Richard post explaining agent loop, sandbox, S3 git memory backup, and available skills](https://x.com/RMladek/status/2105057398566367666) | 14 saves, after the fix | Near | yes | yes | The post covers how an agent works inside (its loop, sandbox, memory backup, and skills), which is the technical material your line says you save. |
| [Cindy Sridharan proposes debugging framework for agents when you can't read the code](https://x.com/copyconstruct/status/2108967806666715591) | 10 new saves, before the fix | Near | yes | yes | A debugging framework for agents is technical material on how agents actually work, which is the kind of thing your line says you save over general AI news. |
| [Kun Chen clarifies his post: agent-written tests unproven, human guidance and e2e matter](https://x.com/kunchenguid/status/2108055737188671760) | 10 new saves, before the fix | Near | yes | yes | The post is about testing and checking agent work, which is the "Verify and automate" topic you taught on 29 Nov, and it is technical material on how agents work. |
| [Cindy Sridharan proposes debugging framework for agents when you can't read the code](https://x.com/copyconstruct/status/2108967806666715591) | 10 new saves, after the fix | Near | yes | yes | The post is about understanding what an agent's AI-written code is doing when you can't read it, which is what your line says you save. |
| [Kun Chen clarifies his post: agent-written tests unproven, human guidance and e2e matter](https://x.com/kunchenguid/status/2108055737188671760) | 10 new saves, after the fix | Near | yes | yes | The post is about how far to trust tests an agent writes and how to check them, which fits your evals and "verify" topics. Your rule on reviewing the code AI writes backs it up more directly than the named line does. |
| [Aaron Levie says agents should eventually choose their own harness](https://x.com/levie/status/2109788979952558255) | Part 3, the week | Taught | yes | yes | It's about agent harnesses, the same theme as the two self-improving harness items you used in Round 3 and the harness lectures you taught. |
| [Alok fine-tuned Qwen3.5-4B into a decision model, reaching 80% accuracy](https://x.com/analogalok/status/2109244293135339916) | Part 3, the week | Near | yes | no | That line is a past pick the files list as "not counted", so it shows no sign you saved or used it, and nothing else in your files mentions fine-tuning small models. |

Every post I lost points on was one it never picked. A check on picks cannot see those, so they go to gaps.md.

One chat each, so small differences are noise.
