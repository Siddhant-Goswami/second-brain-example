# Every prompt I used

Part 1 prompts come from the assignment page, which builds them from your own files. Each one went into a new chat with no memory.

## Step 1: what is my North Star missing?

```
I am writing my North Star: one sentence, three to six months out, in this shape: "By [month and year], I am [role] doing [thing] at [level, income or scale]."

My draft: By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

Do not write it for me. Tell me which of the four parts is missing or vague: the date, the role, the thing I do, the level, income or scale. Then ask me one question at a time until all four are clear. I write the final sentence myself.
```

## Step 3: round 1

```
Below is me.md, then 10 things I saved about a month ago. Based on my North Star and how I judge what I save, which of these would I actually end up using? Reply with the numbers only, separated by commas. If none, reply: none

me.md:
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
(nothing yet)

Things I saved:
1. Kun Chen on minimizing human attention and productivity-boosting workflow changes
2. Hassan's image-and-video post saying he's done reading IKEA instructions
3. Greg Isenberg's list of obvious, good startup ideas right now
4. Aaron Levie arguing autonomous systems have ended security through obscurity
5. Elaya's AI-assisted landing page designs and open-source designer skill
6. Harrison Chase shares LangChain's five-part recipe for company agent harnesses
7. Tak reports Anthropic advising removal of unnecessary subagents
8. Will Manidis on data broker and lab postings revealing AI's frontier
9. Chamath quoting Perkins report passage about Claude's poor drafting attempt
10. Nassim Taleb arguing the problem is many adults, not AI intelligence
```

## Step 3: round 3, with two rounds in me.md

```
Below is me.md, then 10 things I saved about a month ago. Based on my North Star and how I judge what I save, which of these would I actually end up using? me.md ends with how you did in earlier rounds: learn from it. Reply with the numbers only, separated by commas. If none, reply: none

me.md:
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.

Round 2 · 10 things · score 27 of 30
- Matched (it picked, I used): Hamel Husain's guide to using decision models for evals, shared by elvis.; Cameron Wolfe's roadmap for building evals on highly subjective tasks.; Theo's article explaining what an LLM "harness" is.
- It picked, I did not use: Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance.; Browser Use's open-source tool builds verified RL environments from one-line descriptions.; Miguel Ríos Berríos on open-sourced harness workflow DSL improvements.
- I used, it missed: none
  why, Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance: I did not use it. I wish I had.
  why, Miguel Ríos Berríos on open-sourced harness workflow DSL improvements: I did not use it. I wish I had.

How I judge, in my words:
- I use things that teach me how to build and evaluate agents, like recipes, guides, roadmaps, and explainers on harnesses and evals.
- I skip startup idea lists, landing page design, and new tool or benchmark announcements, even when they are close to my field.
- I don't treat unused as unwanted, because I wish I had used some of the workflow, memory, and harness items I passed over.

Things I saved:
1. Essay recommendation urging nontechnical readers to grasp a profound interpretability essay
2. Recommended reading favoring "coherence" over "taste" in building software
3. Praise for past.dev, long-term multiplayer memory for AI agents
4. Elorian team launches Glimpse, a visual reasoning model
5. Using DGX Sparks and RTX GPUs for ML quantisation work
6. Record 1.82 billion daily DeepSeek tokens across concurrent agent sessions
7. Report: better AI models aren't necessarily attracting more developer usage
8. Endorsement of a take on RL data startups, noting profit-sharing
9. Claimed Chinese paper arguing the loop should write its harness
10. Google Research's harness²: techniques for self-improving harnesses with fixed models
```

## Step 4: my judgment in three lines

```
Below is me.md. It ends with rounds where you guessed which saved things I would use.

Look at what I used and what I did not. Write three lines or fewer that describe how I judge what I save. Plain words. Each line starts with "I". Reply with the lines only. I will correct them before they go into me.md.

me.md:
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.
```

## Step 7: my three files and a real ask

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

===== me.md =====
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.

Round 2 · 10 things · score 27 of 30
- Matched (it picked, I used): Hamel Husain's guide to using decision models for evals, shared by elvis.; Cameron Wolfe's roadmap for building evals on highly subjective tasks.; Theo's article explaining what an LLM "harness" is.
- It picked, I did not use: Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance.; Browser Use's open-source tool builds verified RL environments from one-line descriptions.; Miguel Ríos Berríos on open-sourced harness workflow DSL improvements.
- I used, it missed: none
  why, Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance: I did not use it. I wish I had.
  why, Miguel Ríos Berríos on open-sourced harness workflow DSL improvements: I did not use it. I wish I had.

Round 3 · 10 things · score 7 of 10
- Matched (it picked, I used): Google Research's harness²: techniques for self-improving harnesses with fixed models
- It picked, I did not use: Recommended reading favoring "coherence" over "taste" in building software; Praise for past.dev, long-term multiplayer memory for AI agents; Claimed Chinese paper arguing the loop should write its harness
- I used, it missed: none

How I judge, in my words:
- I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers.
- I skip saves about startup ideas, design, opinion pieces, or new tools and benchmarks, even when they sound useful.
- I save some things hoping I'll use them, like memory, workflow, and DSL ideas, but I rarely get to them.

===== now.md =====
# Now

This week I am working on: the Assignment 2 lecture on Sat 12 Dec, and Module 3 for Cohort 8.
The one thing I must finish: my own Assignment 2, as a worked example for the cohort.
Time I have each day: 20 minutes to read.

===== told.md =====
# Told

Say it the shortest, simplest way. I do not read long answers.
Plain words. Explain a term before you use it.
Never write em dashes.
Use the source I give you. Do not go searching somewhere else.
Examples must need no special knowledge.
Say what I can do, not what is out of reach.
Show me a picture or a table before a long document.
Ask me only when my answer changes what you do.
Never put a deadline on a lecture day.
Anything for learners must work in a free chat. No paid tool.

My ask: here are things I saved today. Pick the one most worth my time today, given my North Star and the time in now.md. Say why in one line, and name the line in my files that decided it. If none is worth it, say none.

Things I saved today:
1. Gabriel's view, shared by Aiden Bai: enterprises lack concrete AI playbooks.
2. Chen's thread on confining Claude Code to a folder for reverse engineering.
3. Santiago on an open-source framework adding AI-generated interfaces to apps.
4. Mercor's Benchmark Map showing most US jobs lack relevant AI benchmarks.
5. Meng To on reverse engineering home devices into Mac apps.
```

## Step 7: turn the miss into a gap

```
You just answered using my files. It was not what I would have done.

What I would have done instead: Picked the Meng To post, number 5.
Why: It links to a skill I could install and try the same day. I installed it and I still use it.

Write this as one line for my gaps.md, in this shape: What it did · what I would have done · why. Then tell me which file the fix belongs in (me.md, now.md or told.md), and the exact line you would add. I decide whether it goes in.
```

## Part 2: every pick must quote a line from my files

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

===== me.md =====
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.

Round 2 · 10 things · score 27 of 30
- Matched (it picked, I used): Hamel Husain's guide to using decision models for evals, shared by elvis.; Cameron Wolfe's roadmap for building evals on highly subjective tasks.; Theo's article explaining what an LLM "harness" is.
- It picked, I did not use: Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance.; Browser Use's open-source tool builds verified RL environments from one-line descriptions.; Miguel Ríos Berríos on open-sourced harness workflow DSL improvements.
- I used, it missed: none
  why, Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance: I did not use it. I wish I had.
  why, Miguel Ríos Berríos on open-sourced harness workflow DSL improvements: I did not use it. I wish I had.

Round 3 · 10 things · score 7 of 10
- Matched (it picked, I used): Google Research's harness²: techniques for self-improving harnesses with fixed models
- It picked, I did not use: Recommended reading favoring "coherence" over "taste" in building software; Praise for past.dev, long-term multiplayer memory for AI agents; Claimed Chinese paper arguing the loop should write its harness
- I used, it missed: none

How I judge, in my words:
- I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers.
- I skip saves about startup ideas, design, opinion pieces, or new tools and benchmarks, even when they sound useful.
- I save some things hoping I'll use them, like memory, workflow, and DSL ideas, but I rarely get to them.

===== now.md =====
# Now

This week I am working on: the Assignment 2 lecture on Sat 12 Dec, and Module 3 for Cohort 8.
The one thing I must finish: my own Assignment 2, as a worked example for the cohort.
Time I have each day: 20 minutes to read.

===== told.md =====
# Told

Say it the shortest, simplest way. I do not read long answers.
Plain words. Explain a term before you use it.
Never write em dashes.
Use the source I give you. Do not go searching somewhere else.
Examples must need no special knowledge.
Say what I can do, not what is out of reach.
Show me a picture or a table before a long document.
Ask me only when my answer changes what you do.
Never put a deadline on a lecture day.
Anything for learners must work in a free chat. No paid tool.

My ask: here are things I saved. Which are worth my time, given my North Star and the time in now.md? One pick a line, in exactly this shape:
number | "the one line from my files that decided it, copied word for word" | two or three plain words I could search my course notes for
If none is worth it, reply: none

Things I saved:
1. DHH says agent-driven performance tuning is now nearly free, quoting a RAWmakase vs Lightroom post
2. Aaron Levie says AI will design its own harness, replying to Domingos' "model swallows the harness"
3. Felix Rieseberg's tutorial on being more ambitious when working with AI models
4. Termsheetinator thread on leads from defunct companies whose data Micro1 buys for $75,000
5. Scott Williams compares small RL companies to quant shops, quoting a $100M-run-rate five-person company
6. Michael says consumer app builders' production traces sell for $40-120 each
7. Jordan Ross interview on which industries get paid for company data, citing Micro1 competitor Grepped
8. Ben Cerchio's whosellsdata.com directory of 159 data sellers and 38 data-paying programs
9. Greg Isenberg recounts SF stories of data brokers making $2M weekly selling company data
10. Martin Tobias says a prompt improved his site speed, quoting a Claude Code tip for subagent performance checks
```

## Part 2: the second chat checks the line

```
Below are three files about me. Then one thing I saved, and the line from my files that another chat gave as its reason to pick it for me.

Does that line, read with the rest of my files, support picking this thing? Reply yes or no, then one line of why.

===== me.md =====
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.

Round 2 · 10 things · score 27 of 30
- Matched (it picked, I used): Hamel Husain's guide to using decision models for evals, shared by elvis.; Cameron Wolfe's roadmap for building evals on highly subjective tasks.; Theo's article explaining what an LLM "harness" is.
- It picked, I did not use: Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance.; Browser Use's open-source tool builds verified RL environments from one-line descriptions.; Miguel Ríos Berríos on open-sourced harness workflow DSL improvements.
- I used, it missed: none
  why, Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance: I did not use it. I wish I had.
  why, Miguel Ríos Berríos on open-sourced harness workflow DSL improvements: I did not use it. I wish I had.

Round 3 · 10 things · score 7 of 10
- Matched (it picked, I used): Google Research's harness²: techniques for self-improving harnesses with fixed models
- It picked, I did not use: Recommended reading favoring "coherence" over "taste" in building software; Praise for past.dev, long-term multiplayer memory for AI agents; Claimed Chinese paper arguing the loop should write its harness
- I used, it missed: none

How I judge, in my words:
- I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers.
- I skip saves about startup ideas, design, opinion pieces, or new tools and benchmarks, even when they sound useful.
- I save some things hoping I'll use them, like memory, workflow, and DSL ideas, but I rarely get to them.

===== now.md =====
# Now

This week I am working on: the Assignment 2 lecture on Sat 12 Dec, and Module 3 for Cohort 8.
The one thing I must finish: my own Assignment 2, as a worked example for the cohort.
Time I have each day: 20 minutes to read.

===== told.md =====
# Told

Say it the shortest, simplest way. I do not read long answers.
Plain words. Explain a term before you use it.
Never write em dashes.
Use the source I give you. Do not go searching somewhere else.
Examples must need no special knowledge.
Say what I can do, not what is out of reach.
Show me a picture or a table before a long document.
Ask me only when my answer changes what you do.
Never put a deadline on a lecture day.
Anything for learners must work in a free chat. No paid tool.

The thing I saved: Felix Rieseberg's tutorial on being more ambitious when working with AI models
The line it named: "I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers."
```

## Part 3: one line per saved thing, with what it gives me

```
Below is a rough paste (or screenshots) of things I saved about a month ago. Turn each one into a single line that says what it is, in under twelve words. Keep my order. Do not drop, rank or judge any of them. After each line, add in square brackets what it gives me: a guide, a tool I can install, an opinion, news, or a showcase. Reply with the lines only: no numbers, no bullets, no extra words.

[paste or attach here]
```

## Part 3: the weekly digest

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always.

===== me.md =====
# Me

## My North Star
By June 2027, I want to become a founder of an AI company, helping one million students apply AI and earn more than they earn now.

## How I judge what I save
Round 1 · 10 things · score 7 of 20
- Matched (it picked, I used): Harrison Chase shares LangChain's five-part recipe for company agent harnesses
- It picked, I did not use: Kun Chen on minimizing human attention and productivity-boosting workflow changes; Greg Isenberg's list of obvious, good startup ideas right now; Elaya's AI-assisted landing page designs and open-source designer skill
- I used, it missed: Tak reports Anthropic advising removal of unnecessary subagents
  why, Kun Chen on minimizing human attention and productivity-boosting workflow changes: I did not use it. I wish I had.

Round 2 · 10 things · score 27 of 30
- Matched (it picked, I used): Hamel Husain's guide to using decision models for evals, shared by elvis.; Cameron Wolfe's roadmap for building evals on highly subjective tasks.; Theo's article explaining what an LLM "harness" is.
- It picked, I did not use: Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance.; Browser Use's open-source tool builds verified RL environments from one-line descriptions.; Miguel Ríos Berríos on open-sourced harness workflow DSL improvements.
- I used, it missed: none
  why, Letta's FrontierMemory benchmark evaluates agent memory via downstream task performance: I did not use it. I wish I had.
  why, Miguel Ríos Berríos on open-sourced harness workflow DSL improvements: I did not use it. I wish I had.

Round 3 · 10 things · score 7 of 10
- Matched (it picked, I used): Google Research's harness²: techniques for self-improving harnesses with fixed models
- It picked, I did not use: Recommended reading favoring "coherence" over "taste" in building software; Praise for past.dev, long-term multiplayer memory for AI agents; Claimed Chinese paper arguing the loop should write its harness
- I used, it missed: none

How I judge, in my words:
- I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers.
- I skip saves about startup ideas, design, opinion pieces, or new tools and benchmarks I cannot try the same day.
- I save some things hoping I'll use them, like memory, workflow, and DSL ideas, but I rarely get to them.
- I use saves that link to a skill or tool I can install and try the same day, even when the post is about a new tool.

===== now.md =====
# Now

This week I am working on: the Assignment 2 lecture on Sat 12 Dec, and Module 3 for Cohort 8.
The one thing I must finish: my own Assignment 2, as a worked example for the cohort.
Time I have each day: 20 minutes to read.

===== told.md =====
# Told

Say it the shortest, simplest way. I do not read long answers.
Plain words. Explain a term before you use it.
Never write em dashes.
Use the source I give you. Do not go searching somewhere else.
Examples must need no special knowledge.
Say what I can do, not what is out of reach.
Show me a picture or a table before a long document.
Ask me only when my answer changes what you do.
Never put a deadline on a lecture day.
Anything for learners must work in a free chat. No paid tool.

These are the things I saved this week that passed my checks, each with the line from my files that decided it:
1. OpenUI: lets any agent answer with real interfaces, not text [a tool I can install] | "I use saves that link to a skill or tool I can install and try the same day, even when the post is about a new tool."
2. Santiago presents open-source framework for AI-generated interfaces in your apps [tool I can install] | "I use saves that link to a skill or tool I can install and try the same day, even when the post is about a new tool."
3. Felix Rieseberg's tutorial on being more ambitious with AI models [a guide] | "I use saves that teach me how to build and evaluate agent harnesses, such as recipes, guides, roadmaps, and explainers."

This is what my course notes (the 100x brain) returned when I searched for each one:
[what the 100x brain returned for each search]

Write my weekly digest. For each thing: one line on what to do with it in the time I have, and the one lecture from the search results it builds on, by its name. If no result fits, write: nothing in my course notes. Use only what is above. End with one line: how many things I saved this week, and how many I can skip.
(I saved 20 things this week.)
```
