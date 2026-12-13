---
layout: post
title: "Is the agent worth it? A formula for the human time it saves"
description: "An AI ops agent behind a checker and human approvals is only worth running if it saves human time. A simple formula says when it does: coverage scales the saving, and the one-shot rate decides whether there is one."
redirect_from: /agent-worth-it/
image: /assets/img/posts/agent-worth-it-card.png
math: true
---

An AI ops agent is only worth running if it takes less human time than the way you work today. In [planproof][repo], every step from investigation to fix goes through a small checker, the kernel, and some steps wait for a person to approve. That safety is not free. So I wanted a simple way to say when the whole pipeline pays for itself, and what number to aim for. It is the test the [Google SRE Workbook][toil] sets for any automation that removes toil: the time it saves must at least repay the time it costs. I don't have measured planproof numbers yet, so every number in this post is an illustration, not a result.

**In short:**

- Measure everything in units of T, the time one engineer takes to fix an incident by hand.
- The saving per incident is S = c × [p − a·r − (1 − p)·k]. Coverage c and one-shot rate p are the two big unknowns.
- Coverage only scales the saving. The one-shot rate decides if there is any saving at all.
- With illustrative guesses (a·r = 0.1, k = 0.5), p must beat 0.4 just to break even.
- The bar I suggest: E = c × p of at least 0.5, with p of at least 0.7 on the incidents the kernel covers.
- Then compare S with your real alternative, like an engineer with an agent session, on the same replayed incidents.

To get a feel for the formula, try [the small browser game][game]: two toy towns face the same 40 incidents, and you tune the agent to see when it saves time.

## The pipeline in one paragraph

An alert comes in. The agent investigates with read-only actions, then proposes a fix as a plan. The kernel checks each step of the plan, and some steps need a person to approve. An executor runs the plan, and a check confirms the fix worked. If the kernel can't express an action the incident needs, a person does the whole thing by hand. I wrote about how the kernel checks a plan in an earlier post, ["Don't trust the AI's plan. Trust a checker small enough to read."][planproof]

## The pieces

| Symbol | Meaning | Unit |
| --- | --- | --- |
| T | time for one engineer to fix an incident by hand | minutes |
| c | share of incidents where the kernel can express every action needed, read-only and fix | share |
| c_r, c_w | coverage of read-only actions and of fix actions; c ≈ c_r × c_w if they are independent | share |
| p | chance a covered fix works first time and passes the check | probability |
| a | share of fixes that need a person to approve | share |
| r | time to approve, as a share of T | share of T |
| k | extra cost of a bad attempt: rollback, cleanup, confusion | share of T |

Coverage is counted per incident. One missing action is enough to send the incident back to a person. That is why the read-only side and the fix side multiply.

## Expected human time per incident

Every term below is an expected cost in units of T, so the terms can be added.

- An uncovered incident (chance 1 − c) costs 1, because a person does it by hand.
- A covered incident costs the approval, a·r, which you pay whether or not the fix works.
- With chance 1 − p the fix fails. Then a person still fixes it by hand (1) and cleans up the bad attempt (k).

$$
\frac{H}{T} = (1 - c) + c\,\big[\,a r + (1 - p)(1 + k)\,\big]
$$

The saving is what is left of the manual cost of 1:

$$
S = 1 - \frac{H}{T} = c\,\big[\,1 - a r - (1 - p)(1 + k)\,\big]
$$

## Why p looks odd in the short form

Expand (1 − p)(1 + k). The 1 in the bracket cancels against part of it, and you get the short form:

$$
S = c\,\big[\,p - a r - (1 - p)\,k\,\big]
$$

This looks like a probability minus a rate, but it is not. The p here really is 1 − (1 − p): a manual fix of cost 1 that you avoid with probability p. Every term is still a probability times a cost in units of T. The unfolded form is easier to trust, and the short form is easier to reason with.

The model assumes you pay for the approval even when the fix fails. I think that is realistic, because the reviewer reads the plan before anyone knows the result.

## What falls out

**Coverage only scales the saving.** c sits outside the bracket. More coverage makes a good system save more and a bad system lose more. It never turns a loss into a gain.

**The one-shot rate decides if there is any saving.** S is positive only when the bracket is positive:

$$
p > \frac{k + a r}{1 + k}
$$

As an illustration, take approval at 10% of the work (a·r = 0.1). Then the break-even point depends on how much a bad attempt costs:

| Cost of a bad attempt, k (share of T) | Break-even p |
| --- | --- |
| 0, harmless | 0.10 |
| 0.5, half a manual fix | 0.40 |
| 1, a full manual fix | 0.55 |
| 2, two manual fixes | 0.70 |

The worse a failed fix is, the closer you need to be to always right. This is the real case for the kernel. By keeping bad attempts small and easy to roll back, it lowers k, and that lowers the bar for p.

## How the saving grows with p

Here is an illustration with made-up but plausible values, c = 0.7, a·r = 0.1 and k = 0.5:

| One-shot rate p | Saving S (share of manual time) |
| --- | --- |
| 0.4 | 0% |
| 0.5 | 10.5% |
| 0.6 | 21% |
| 0.7 | 31.5% |
| 0.8 | 42% |
| 0.9 | 52.5% |
| 1.0 | 63% |

Even a perfect agent saves at most c × (1 − a·r), which is 63% here. The rest is the incidents it can't touch, plus the approvals. It is the same ceiling as [Amdahl's law][amdahl]: speeding up part of the work can never save more than that part.

## The benchmark

I suggest one headline number, E = c × p, the end-to-end one-shot rate. It is the share of all incidents the system takes from alert to verified fix in one go. As a starting target, not a measured result, I'd aim for E of at least 0.5, with p of at least 0.7 on covered incidents.

What this means to an operator:

- **E = 0.5:** half of all incidents need at most a glance and an approve tap. The other half look like today.
- **p = 0.7:** a fix that reaches you is right 7 times in 10. Approving stays a quick check, not a second investigation. If p drops much lower, reviewers start to re-investigate every plan, r goes up, and the saving melts. This is one of the [ironies of automation][ironies]: checking a machine's work well can take as much skill as doing it.
- **Safety margin:** p = 0.7 keeps you at or above break-even as long as a bad attempt costs no more than two manual fixes. At k = 2 the saving is exactly zero (see the break-even table above).
- **Coverage:** together the two numbers need coverage of at least 0.5 / 0.7 ≈ 0.71. At that point, with a·r = 0.1 and k = 0.5, the saving is about 32% of manual time.

Why not track S itself? S depends on r and k, which are hard to measure early. E and p you can count directly from replayed incidents: did the kernel cover it, and did the first fix pass the check?

## Measure it against the alternative

A positive S only means the pipeline beats doing everything by hand. That is not the real competitor. The real one is probably an engineer with an agent session, who may get faster too. Don't assume it: in [METR's 2025 trial][metr], experienced open-source developers took 19% longer with AI tools, while believing they were faster. Replay the same past incidents through both, measure the human time, and compute each saving. planproof is worth having only if its S is higher, or if the two are close and the kernel buys safety the agent session can't.

## What the model leaves out

- **Bad fixes that pass the check.** The model assumes a failed fix is caught. A wrong fix that looks right costs far more than k, so the quality of the check is part of p.
- **Help on uncovered incidents.** I count an uncovered incident as a full manual fix. The agent's read-only investigation may still save time there, so the real saving can be higher.
- **Time to find out an incident is not covered.** If the agent tries and then gives up, that time adds to the cost of 1.
- **Independence.** c ≈ c_r × c_w only holds if read-only gaps and fix gaps hit different incidents. Measure c directly when you can.
- **More than one try.** One shot is the strict case. A second try with feedback would raise the effective p, but it adds review time. Code benchmarks call this pass@k, after the [Codex paper][codex]; p here is pass@1.

## What I'd take away

- Measure in units of one manual fix, and every cost adds up cleanly.
- Coverage scales the saving. The one-shot rate decides whether there is a saving.
- Make bad attempts cheap (small k) and the bar for p drops.
- Track E = c × p and p on replayed incidents, and aim for E ≥ 0.5 and p ≥ 0.7.
- Then beat the engineer with an agent session, not just the manual baseline.

*Claude drafted this post and I edited it.*

[repo]: https://github.com/billykong/planproof
[planproof]: /planproof/
[toil]: https://sre.google/workbook/eliminating-toil/
[amdahl]: https://en.wikipedia.org/wiki/Amdahl%27s_law
[ironies]: https://en.wikipedia.org/wiki/Ironies_of_Automation
[metr]: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
[codex]: https://arxiv.org/abs/2107.03374
[game]: /agent-worth-it-game/
