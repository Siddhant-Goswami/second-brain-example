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
| 2 | [hraness scaled to 1,000 PRs per day using many parallel coding agents](https://x.com/hraness/status/2103632703178285184) (@hraness, 25 Sep) |  |  |  |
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

I picked only 14 and missed 1 (Sully reviewing all code) · I would have picked 14 and 1 · I taught this on 10 Oct in Lecture 6: Databases and domain modelling: "Every round you skip understanding adds to a debt"

**Fix belongs in:** me.md, under "How I judge, in my words".

**Line to add:**

- I save posts about reading and checking AI-written code myself, because I teach that skipping understanding builds debt.

You decide if it goes in.
```

| | Files after Part 1 | With the fix in me.md |
|---|---|---|
| The fourteen saves the gap came from | 0 of 20 | 10 of 20 |
| Ten saves it had never seen | 10 of 10 | 10 of 10 |

The fix found the post it came from. The new ten were already right, before and after.

## What the checks did

The rule passed every pick. The second chat said no twice, both times on a near pick. It never stopped a pick I taught.

| It picked | Test | Did I teach it? | Line in my files? | Second chat | Why |
|---|---|---|---|---|---|
| [Richard post explaining agent loop, sandbox, S3 git memory backup, and available skills](https://x.com/RMladek/status/2105057398566367666) | 14 saves, before the fix | Near | yes | yes | The post covers the agent loop (the harness) and memory backup, which are the topics you are teaching C8 now, and your past matches were harness explainers like this. |
| [Sully says he abandoned vibe coding and now personally reviews all code thoroughly](https://x.com/SullyOmarr/status/2103330025210863908) | 14 saves, after the fix | Taught | yes | yes | Sully reviewing all his AI-written code himself is the same habit you teach, and it matches your saved rule about reading and checking AI-written code yourself. |
| [Richard post explaining agent loop, sandbox, S3 git memory backup, and available skills](https://x.com/RMladek/status/2105057398566367666) | 14 saves, after the fix | Near | yes | yes | The post explains how an agent is built (loop, sandbox, memory), which is the harness and agent memory teaching you do now, and it is an explainer, not a product launch. |
| [Cindy Sridharan proposes debugging framework for agents when you can't read the code](https://x.com/copyconstruct/status/2108967806666715591) | 10 new saves, before the fix | Near | yes | yes | The line lists harnesses and evals, and debugging an agent you can't read is a way of checking that it works, which ties to your "Verify and automate" masterclass and to your North Star goal of students verifying their own system. |
| [Chamath highlights Satya Nadella's article on models as insider risks, verification, evidence](https://x.com/chamath/status/2108939308350775596) | 10 new saves, before the fix | Taught | yes | yes | It's an article, not a product launch or marketplace news, and its verification and evidence angle ties to what you teach (evals, "Verify and automate") and to your North Star of students who verify what they ship. |
| [Cindy Sridharan proposes debugging framework for agents when you can't read the code](https://x.com/copyconstruct/status/2108967806666715591) | 10 new saves, after the fix | Near | yes | no | That line is about reading and checking AI-written code yourself, but this post is about debugging agents when you can't read the code, so it fits your other rules (harnesses, evals, a clear idea for students) better than this one. |
| [Chamath highlights Satya Nadella's article on models as insider risks, verification, evidence](https://x.com/chamath/status/2108939308350775596) | 10 new saves, after the fix | Taught | yes | yes | the line says students "verify" what they ship, and your files show you teach verification (Masterclass: Verify and automate) and save posts on checking AI work, which this article on verification and evidence fits. |
| [Aaron Levie says agents should eventually choose their own harness](https://x.com/levie/status/2109788979952558255) | Part 3, the week | Taught | yes | yes | Harnesses are a topic you are teaching, and you used the same idea (the loop writing its own harness) in Round 3. |
| [Martin Tobias says a Claude Code site-performance prompt shows skilled developers still matter](https://x.com/MartinGTobias/status/2110288027721609268) | Part 3, the week | Near | yes | no | The post is a general take that skilled developers still matter, not a guide to reading and checking AI-written code, so it gives you no clear idea to hand students. |

Every post I lost points on was one it never picked. A check on picks cannot see those, so they go to gaps.md.

One chat each, so small differences are noise.
