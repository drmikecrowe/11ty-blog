---
layout: post
title: "Yes, but are you measuring it?"
description: "I split one long agent command into nine small skills. Every quality gate passed, and the same job cost 36% more. Here is what a replay harness caught, and what I learned about which metrics to trust."
date: 2026-12-11T05:25:54.000Z
draft: false
categories:
    - tech
tags:
    - ai
    - agents
    - sdlc
    - cost
    - measurement
author: Mike Crowe
seo:
    title: "Yes, but are you measuring it?"
    description: "I split one long agent command into nine small skills. Every quality gate passed, and the same job cost 36% more. Here is what a replay harness caught, and what I learned about which metrics to trust."
    image: images/featured.jpg
featured_image: images/featured.jpg
excerpt: "I refactored an agent command into nine tidy skills and pushed the boring work to a cheaper model. Every gate passed. The same job cost 36% more and took 62% longer. I only know because I measured."
---
I split one long AI agent command into nine small, tidy skills, and I sent the boring work to a cheaper model. The same job then cost 36% more and took 62% longer.

Every quality gate passed. A judge model compared the output of the old version and the new version and called them equivalent. If I had stopped at "does it still work?", I would have shipped it and felt good about it.

| Median of 3 runs | Before | After my "cleanup" |
| --- | --- | --- |
| Total cost, every model | $2.08 | $2.82 |
| Wall time | 260 s | 422 s |
| Main-session tokens | 3.36M | 4.97M |
| Turns | 42 | 59 |

Here's the thing: the refactor was a good idea. I still think so. It was also wrong in ways I could not see by reading it, and I only found out because I had built a way to measure it.

## What I was trying to do

I've been building an AI-driven delivery process this year. I've written about [where AI belongs in software delivery](https://pinnsg.com/people-approve-agents-check/) and about [the tests that would not notice](https://pinnsg.com/the-tests-that-would-not-notice/). One piece of that process is a `build` command. An agent takes an approved spec, writes failing tests, writes the code, runs the checks, sends the diff to an adversarial reviewer, and stops when everything is green.

That command had grown into a 122-line prompt leaning on a 423-line reference file. No part of it could run alone, and no part of it could be checked alone. So I planned a refactor with two goals:

- **Isolation.** Each part of the work becomes its own small skill: write the failing test, make it pass, refactor, run the checks, and so on. Nine skills, each with one job.
- **Cost control.** Waiting on a test suite is not work that needs the most expensive model. So each run of the checks goes to a subagent on the smallest model.

Both of those sound obviously right. (That should have been my first warning.)

## The harness that caught it

A few weeks earlier I had built a replay harness, mostly out of paranoia. It takes a pinned starting point, a small demo story ("add a `reset(key)` method to a rate limiter"), and runs the same command twice in throwaway clones: once with the plugin from `main`, once with the plugin from my branch. Three runs a side. Then it does two things:

1. A judge model reads what both sides committed and says whether the results are comparable.
2. It compares the cost of the two sides.

The first check passed. All six runs finished. Every gate said ready. The judge found two differences, both cosmetic (where a method sat in the file, and how long its docstring was).

The second check failed, and not by a little.

## Where the money went

My first guess was the skill text. Nine skills is a lot of words to load. That guess was wrong. All of the skills together came to about 6,000 tokens, which is close to what the old version read from its one big reference file.

The real answer took me a while to see, and it is the most useful thing I learned in this whole exercise:

**The cost of an agent session is the number of calls times the size of the context.**

Every time the agent takes a step, the model reads the entire conversation again. Most of that is a cache read, and cache reads are cheap, but they are not free, and at 90,000 tokens of context they add up fast. In my runs, one extra step cost about 90k tokens. It does not matter whether the step did something big or something trivial.

Once I looked at it that way, the damage was easy to find:

- **The cheap model made every check more expensive.** Sending a check run to the small model cost about one cent of small-model time. It also cost the main session one call to start the subagent and a second call to read the result, because my skill said (reasonably!) not to trust the subagent's report. Two calls at 100k tokens each on the expensive model, to save a five-second wait that cost nothing in the first place. A command that sits and waits burns no tokens.
- **It was slower, too.** The check took 5 or 6 seconds when the session ran it directly. Through a subagent it took 15 to 19.
- **I had turned one check run into five.** When I split the loop into three skills, the "make it pass" skill picked up a line that said to run the full checks after every passing test. The old version ran them once, at the end. Nobody asked for that change. It fell out of how I worded the split.
- **"One scenario at a time" backfired.** The old version wrote all nine tests, watched all nine fail, and wrote one method. The new version wrote one test, made it pass, and then discovered that the other eight tests passed immediately, because the method already existed. Each of those then needed extra proof that it could fail. More steps, and weaker evidence.

So my cost-control feature was the single biggest source of new cost. What a PITA.

## The fix

The fix was not to throw out the refactor. The nine skills stayed. Four habits of the wording changed:

1. The loop runs once per **slice** (the group of scenarios that one code change serves), not once per scenario.
2. The checks run once per pass, not after every passing test.
3. A quick, selected check run stays in the main session as one command. Only the long runs go to the small model.
4. If the checks already ran on exactly this code, the command does not run them again.

Same harness, same story, three more runs. That got me back to even: $2.04 against $2.08. Measuring that rerun turned up two more one-line fixes (the agent was loading text it did not need), so I made them and ran it a final time:

| Median of 3 runs | Before | First refactor | Reworded | Final |
| --- | --- | --- | --- | --- |
| Total cost, every model | $2.08 | $2.82 | $2.04 | $1.84 |
| Wall time | 260 s | 422 s | 246 s | 256 s |
| Main-session tokens | 3.36M | 4.97M | 3.18M | 2.85M |
| Turns | 42 | 59 | 51 | 48 |

![Median cost per build for four versions of the workflow. Before $2.08, first refactor $2.82, reworded $2.04, final $1.84.](images/cost-by-version.png)

So now I have the isolation I wanted, and the job costs 12% *less* than the version I started with. All three of the new runs landed between $1.83 and $1.84, which is below the cheapest run of the original ($1.91). The refactor that cost me 36% turned into a real saving, once I could see where the money was going.

## Then I had to fix the measurement

Look at the last row of that table. Turns went *up* against the original, from 42 to 51 on the first rerun and 48 on the last, while cost went down. My harness was set to fail the case if any of turns, tokens, or wall time got worse. So the first time I reran the reworded version, which was cheaper and faster, it still printed `case: fail`.

It turned out my metrics had their own bugs:

- **Turns punished the thing I wanted.** In my harness, loading a skill by name counts as two turns and costs almost nothing. A rule on turns fails a design for being modular.
- **Tokens could be gamed.** My token count covered the main session only. Move work to a subagent and that number drops while the real bill goes up. That is exactly the trap I had walked into on purpose.
- **Wall time matters, but less.** I care if a build takes twice as long. I do not care about 11 seconds.

The honest number is **dollars across every model**. It is the only one you cannot improve by moving work somewhere the meter does not look. So that is now the metric that decides, wall time gets a wide band, and turns and tokens are in the report as explanation only.

If you measure a thing, you have to say which numbers are critical and which are just interesting. I had three numbers, treated them as equal, and none of them was the one I cared about.

## What I'd tell you to take from this

- **"It still works" is half a test.** My gates check correctness. They were all green while the cost went up by a third. For an agent workflow, cost and time are behavior, and they regress like behavior.
- **Count calls, not words.** I spent my worry on prompt length. The cost was in the number of steps. Trimming a prompt saves a little on every call. Removing a call saves the whole context.
- **A cheaper model is not automatically cheaper.** Delegation has overhead on the expensive side: a call to hand off, a call to check. If the work was a five-second wait, there was nothing to save.
- **Your intuition about agent cost is probably as bad as mine.** I designed this. I wrote the plan. I would have bet money the refactor was cheaper.

### The caveats

I'd be a hypocrite to skip these:

- Three runs a side on one small demo story. The "before" runs alone ranged from $1.91 to $2.25, so I would not hang much on the exact 12%. I do trust the direction, because every final run beat every original run.
- The 36% was well outside the noise too. That part I trust.
- I did not run the "before" side again for the final comparison. I reused its three recorded runs.
- On a project where the checks take ten minutes instead of five seconds, the subagent overhead is a rounding error, and the answer could flip. That's the point. I don't know until I measure it there.

![The cost of every run for each version. The original runs spread from $1.91 to $2.25, the first refactor from $2.48 to $3.03, the reworded version from $1.84 to $2.11, and the final version sits between $1.83 and $1.84.](images/every-run.png)

I pushed subagents too hard because the idea was tidy and I liked it. The harness did not care how much I liked it. So the next time somebody tells me their agent setup is cleaner, cheaper, or faster (and that somebody is usually me), I have one question: yes, but are you measuring it?

Build the measurement before the refactor, because after the refactor you will be far too pleased with yourself to go looking.

_This post was written with AI assistance (Claude) for structure and formatting. The refactor, the numbers, and the opinions are entirely my own._

_Have your own "the cleanup made it worse" stories? Hit me up on [GitHub](https://github.com/drmikecrowe) or wherever you found this post._
