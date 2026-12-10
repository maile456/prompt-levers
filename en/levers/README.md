# 🔧 Lever Catalog

[English](README.md) | [简体中文](../../levers/README.md)

> **Lever** = a prompting technique that changes *how* AI thinks, not just *what* it does.
> Ordinary prompts tell AI what to do; lever prompts reshape its reasoning path.

This project catalogs **8 categories and 41 cognitive levers**. Every prompt in the domain files is tagged with the levers it uses, e.g. `#order-of-magnitude` `#contradictory-constraints`.

| Category | Core Effect | Levers |
|---|---|---|
| [A. Goals](#a-goals--push-targets-to-the-extreme) | Push targets to the extreme | `#order-of-magnitude` · `#extreme-compression` · `#zero-out` · `#ideal-end-state` · `#10x-better` |
| [B. Constraints](#b-constraints--force-creativity-through-limits) | Force creativity through limits | `#contradictory-constraints` · `#resource-deprivation` · `#forced-tradeoff` · `#ban-the-obvious` · `#strict-format` |
| [C. Perspectives](#c-perspectives--change-the-lens) | Change the lens | `#standard-anchoring` · `#adversarial-lens` · `#roundtable` · `#novice-lens` · `#user-embodiment` · `#cross-domain` |
| [D. Time](#d-time--move-along-the-timeline) | Move along the timeline | `#infinite-time` · `#future-hindsight` · `#pre-mortem` · `#from-scratch` · `#time-compression` |
| [E. Search](#e-search--leave-nothing-unexamined) | Leave nothing unexamined | `#exhaustive-search` · `#inversion` · `#first-principles` · `#root-cause` · `#second-order-effects` · `#counterexample` |
| [F. Structure](#f-structure--scaffold-the-thinking) | Scaffold the thinking | `#multi-option` · `#scoring-matrix` · `#mece` · `#analogy-mapping` · `#scale-shift` |
| [G. Metacognition](#g-metacognition--make-ai-examine-itself) | Make AI examine itself | `#self-critique` · `#iterative-push` · `#confidence-tags` · `#ask-first` · `#expose-assumptions` |
| [H. Verification](#h-verification--prevent-confident-hallucinations) | Prevent confident hallucinations | `#falsifiable` · `#steelman` · `#evidence-chain` · `#red-team` |

---

## A. Goals — Push Targets to the Extreme

### `#order-of-magnitude`
- **Why it works**: A 10% gain only needs tweaks; a 100x gain forces a completely different approach.
- **Pattern**: Make ___ 100x faster / cheaper / better.
- **Example**: Make this endpoint 100x faster. Identify the real bottleneck first, then propose concrete solutions with estimated gains.
- **Tip**: 100x is a direction—follow up with "What is the realistic upper bound?"

### `#extreme-compression`
- **Why it works**: Slashing size by 90% forces the true essence to surface.
- **Pattern**: Achieve the same ___ with 1/10 of the ___.
- **Example**: Compress this 50-page proposal into 1 page without losing decision-making value.

### `#zero-out`
- **Why it works**: "Reduce" invites patches; "zero" demands structural redesign.
- **Pattern**: How do we achieve zero ___?
- **Example**: How do we achieve zero-touch deployments? How do we achieve zero support tickets?

### `#ideal-end-state`
- **Why it works**: Defining perfection first and working backward breaks status-quo bias.
- **Pattern**: What does the ultimate version of this look like? Working backward, what is step one?

### `#10x-better`
- **Why it works**: Users rarely switch for a 10% improvement—they switch for 10x.
- **Pattern**: How do we make this 10x better than the best existing alternative, not just 10% better?

---

## B. Constraints — Force Creativity Through Limits

### `#contradictory-constraints`
- **Why it works**: Satisfying two seemingly conflicting demands requires real insight into essentials and redundancy.
- **Pattern**: Do ___ while keeping / improving ___.
- **Example**: Cut half the code while preserving every feature. Cut cost in half while improving UX.

### `#resource-deprivation`
- **Why it works**: Removing a key resource forces alternative paths.
- **Pattern**: How would you do this with zero ___ (budget / dependencies / team / internet)?
- **Example**: With zero budget, how do we get our first 1,000 users?

### `#forced-tradeoff`
- **Why it works**: Wanting everything is easy; keeping only one reveals true priorities.
- **Pattern**: If you could only keep one, which one and why?
- **Example**: Out of these 20 features, you can only keep 3. Which 3?

### `#ban-the-obvious`
- **Why it works**: Blocking the first-instinct answer forces second-order thinking.
- **Pattern**: Without using ___, how else could you solve this?
- **Example**: Without adding caching, how do we make this page 10x faster? Without discounting, how do we double sales?

### `#strict-format`
- **Why it works**: Tight format limits force crisp, disciplined thought.
- **Pattern**: Exactly 3 bullets / One sentence / Under 50 words.
- **Example**: Explain in one sentence why this product deserves to exist.

---

## C. Perspectives — Change the Lens

### `#standard-anchoring`
- **Why it works**: Setting a high bar pulls output quality toward that bar.
- **Pattern**: Review / polish this to the standard of ___ (world-class expert / iconic figure / top organization).
- **Example**: Review this code to John Carmack's standard. Edit this essay to *The Economist*'s standard.

### `#adversarial-lens`
- **Why it works**: An enemy spots weaknesses faster than an ally.
- **Pattern**: You are ___ (a hacker / our fiercest competitor / the harshest reviewer). Attack this.
- **Example**: You are our strongest competitor. How would you beat us within a year?

### `#roundtable`
- **Why it works**: Multiple roles debating each other uncover single-perspective blind spots.
- **Pattern**: Review this as ___, ___, and ___. Have them debate, then synthesize a conclusion.
- **Example**: Review this plan as CTO, CFO, frontline user, and legal counsel.

### `#novice-lens`
- **Why it works**: Explaining to a beginner tests real understanding; beginner questions are often the most penetrating.
- **Pattern**: Explain this to a 5-year-old / complete outsider. What is the first question they would ask?

### `#user-embodiment`
- **Why it works**: First-person walkthroughs expose friction that detached analysis misses.
- **Pattern**: You are ___ (specific persona). Describe your experience step by step in first person, marking every moment of friction.

### `#cross-domain`
- **Why it works**: Another field may have already solved an isomorphic problem.
- **Pattern**: How would a biologist / military strategist / game designer solve this?
- **Example**: If we view product growth through an epidemiology model, what strategies emerge?

---

## D. Time — Move Along the Timeline

### `#infinite-time`
- **Why it works**: Removing "good enough for now" unlocks the ideal architecture or solution.
- **Pattern**: Assume you have infinite time and resources. Re-evaluate ___.

### `#future-hindsight`
- **Why it works**: Looking back from the future clarifies long-term consequences.
- **Pattern**: Looking back 10 years from now, what part of this decision will we regret most?

### `#pre-mortem`
- **Why it works**: Assuming failure has already happened uncovers far more risks than asking "what are the risks?"
- **Pattern**: Assume this project completely failed one year from now. Write the post-mortem report.

### `#from-scratch`
- **Why it works**: Eliminates path dependence and sunk-cost bias.
- **Pattern**: If you were building this from scratch today, would you design it this way? What would you do differently?

### `#time-compression`
- **Why it works**: Extreme time limits strip everything down to the highest-leverage actions.
- **Pattern**: If you only had 1 hour / 1 day / 1 week, what would you do?

---

## E. Search — Leave Nothing Unexamined

### `#exhaustive-search`
- **Why it works**: Asking for "all" shifts AI from giving a few examples to systematic enumeration.
- **Pattern**: Find all ___, grouped by ___, leaving nothing out.

### `#inversion`
- **Why it works**: It is often easier to see how to guarantee failure than how to guarantee success—then avoid those traps.
- **Pattern**: What are the 10 most effective ways to make ___ completely fail?

### `#first-principles`
- **Why it works**: Stripping away conventions down to fundamental truths enables fresh reconstruction.
- **Pattern**: Ignore industry conventions. Starting from basic facts, what is the true nature of this problem?

### `#root-cause`
- **Why it works**: Asking "why" five times digs past symptoms to the actual cause.
- **Pattern**: Ask "why" 5 times in a row to find the root cause of this problem.

### `#second-order-effects`
- **Why it works**: Most people stop at immediate outcomes and miss downstream ripple effects.
- **Pattern**: What happens after we do this? And then what? And after that?

### `#counterexample`
- **Why it works**: One solid counterexample can overturn a flawed conclusion.
- **Pattern**: Find counterexamples or scenarios that break this conclusion.

---

## F. Structure — Scaffold the Thinking

### `#multi-option`
- **Why it works**: Prevents premature convergence on the first idea.
- **Pattern**: Propose 3–5 fundamentally different approaches (not variations of the same idea), compare them, then recommend one.

### `#scoring-matrix`
- **Why it works**: Turns vague intuition into explicit, comparable criteria.
- **Pattern**: Score each option 1–10 across ___, ___, and ___, with clear rationale.

### `#mece`
- **Why it works**: Mutually Exclusive, Collectively Exhaustive breakdowns prevent overlaps and blind spots.
- **Pattern**: Break this problem into a MECE tree of sub-problems.

### `#analogy-mapping`
- **Why it works**: Bridges unfamiliar concepts to familiar ones—and naming where the analogy breaks sharpens precision.
- **Pattern**: Explain ___ using an analogy to ___, and explicitly note where the analogy breaks down.

### `#scale-shift`
- **Why it works**: Scaling up or down by 1,000x exposes what breaks at the extremes.
- **Pattern**: If scale were 1/1,000x or 1,000x larger, which parts of this approach would fail?

---

## G. Metacognition — Make AI Examine Itself

### `#self-critique`
- **Why it works**: Generating an answer, critiquing it harshly, then revising consistently beats a single pass.
- **Pattern**: Give your answer, critique it harshly, then produce an improved version.

### `#iterative-push`
- **Why it works**: First responses are often conservative; pushing harder unlocks deeper insights.
- **Pattern**: What else? What did you miss? Be twice as strict.

### `#confidence-tags`
- **Why it works**: Forces AI to separate solid facts from guesses, reducing hallucinations.
- **Pattern**: Tag every claim with confidence (High / Medium / Low) and mark guesses as "Speculation".

### `#ask-first`
- **Why it works**: Clarifying missing context beats guessing.
- **Pattern**: Before answering, ask me the 5 questions that would most improve your response.

### `#expose-assumptions`
- **Why it works**: Many fatal errors hide in unstated premises.
- **Pattern**: List every hidden assumption in this plan/argument and identify the most fragile ones.

---

## H. Verification — Prevent Confident Hallucinations

### `#falsifiable`
- **Why it works**: Advice that cannot be tested has little value.
- **Pattern**: Attach a concrete verification method and success criterion to every recommendation.

### `#steelman`
- **Why it works**: Building the strongest possible opposing case avoids strawman reasoning.
- **Pattern**: Present the strongest possible argument against this position, then respond to it.

### `#evidence-chain`
- **Why it works**: Requiring explicit backing curtails fabrication.
- **Pattern**: State the basis for every claim; explicitly flag anything unsupported.

### `#red-team`
- **Why it works**: Switching to a dedicated adversarial reviewer prevents rubber-stamping.
- **Pattern**: Switch to a red-team persona dedicated solely to finding flaws in this conclusion.

---

## 🧪 How to Discover a New Lever

A strong lever typically meets three criteria:
1. **Changes the reasoning path**, not just the formatting;
2. **Transfers across domains**;
3. **Can be stated in one sentence**.

Found a new lever? See [CONTRIBUTING.md](../../CONTRIBUTING.md) to submit it.
