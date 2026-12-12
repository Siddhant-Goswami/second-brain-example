# Part 2: the check, tested

Eighteen older saves that no round had used. I know what I did with each, so I can score any change.

1. The LLM picks, and quotes the line from my files that decided each pick.
2. A rule: is that line really in my files, word for word? By hand: copy the line and search for it.
3. A second chat: does that line support this pick? Yes or no.
4. I look only at the ones that failed.

## What happened

The rule passed all 7 picks. The second chat said no 5 times.

| It picked | Files | What I did | Line in my files? | Second chat | Why |
|---|---|---|---|---|---|
| [Felix Rieseberg's tutorial on being more ambitious when working with AI models](https://x.com/felixrieseberg/status/2110023283169247623) | after Part 1 | Never used | yes | no | The line is about harness-building guides, and a tutorial on being more ambitious with AI models is general advice, not a recipe or guide for building or evaluating agent harnesses. |
| [Hanako shares a Boris Cherny prompt turning Opus 5.5 into a job-finishing harness](https://x.com/hanakoxbt/status/2109035317684834669) | after Part 1 | Never used | yes | yes | A prompt that makes a model finish jobs is a short harness recipe, like the Harrison Chase recipe and Theo's explainer that you used, and you can read it in your 20 minutes. |
| [Cindy Sridharan proposes a framework for debugging agent-written code without reading it](https://x.com/copyconstruct/status/2108967806666715591) | after Part 1 | Used | yes | yes | A framework for checking agent-written code is a how-to for judging agent output, which is close to the eval guides and roadmaps you actually use. |
| [Felix Rieseberg's tutorial on being more ambitious when working with AI models](https://x.com/felixrieseberg/status/2110023283169247623) | with the gap fix | Never used | yes | no | The line is about harness recipes, guides, and explainers, but a tutorial on being more ambitious with AI models is general advice, not something that teaches how to build or evaluate agent harnesses. |
| [Martin Tobias says a prompt improved his site speed, quoting a Claude Code tip for subagent performance checks](https://x.com/MartinGTobias/status/2110288027721609268) | with the gap fix | Used | yes | no | The line is about saves that link to a skill or tool you can install, and this one is a prompt tip about site speed, with nothing to install and not a recipe, guide, or explainer for building agent harnesses. |
| [Hanako shares a Boris Cherny prompt turning Opus 5.5 into a job-finishing harness](https://x.com/hanakoxbt/status/2109035317684834669) | with the gap fix | Never used | yes | no | That line is about saves that teach (recipes, guides, explainers), and this is a prompt you run, so the "try it the same day" line fits it better, and only if it works in a free chat. |
| [Cindy Sridharan proposes a framework for debugging agent-written code without reading it](https://x.com/copyconstruct/status/2108967806666715591) | with the gap fix | Used | yes | no | The line is about building and evaluating agent harnesses (the setup around an AI model), but this save is about debugging code an agent wrote, and "proposes a framework" sounds like an opinion piece, which you usually skip. |

It stopped 3 of the 4 picks I never used. It also stopped 2 of the 3 picks I did use. So a no is now a flag for me to look at, not a stop.

## Feeding the gap back

| | Picks as they came | If every no were a stop |
|---|---|---|
| Files after Part 1 | 8 of 30 | 9 of 30 |
| With the gap fix in me.md | 18 of 30 | 0 of 30 |

One chat each, so small differences are noise.
