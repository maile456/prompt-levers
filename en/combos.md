# 🧬 Universal Combos

[English](combos.md) | [简体中文](../combos.md)

> One lever shifts one axis; combining 2–4 levers transforms the entire output.
> Replace `[Target]` with your code, plan, essay, or decision and use immediately.

## Combining Rules

1. **Diverge → Converge**: Open up with `#multi-option`, `#infinite-time`, or `#cross-domain`, then narrow with `#forced-tradeoff` or `#scoring-matrix`.
2. **Attack → Repair**: Expose flaws with `#adversarial-lens` or `#pre-mortem`, then fix with `#standard-anchoring` or `#contradictory-constraints`.
3. **Always End with Verification**: Close with `#falsifiable`, `#confidence-tags`, or `#self-critique` to curb hallucinations.
4. **Cap at 4 Levers**: Too many levers dilute focus. Split complex work across multiple turns.

---

## 🗡️ 1. Red vs. Blue
**Use for**: Exposing fatal flaws in any plan or system.
```text
Round 1 (Red Team): You are the adversary most determined to make [Target] fail. Find every weakness and rank by severity.
Round 2 (Blue Team): You now own [Target]. Defend against each weakness with concrete fixes.
Round 3 (Judge): Evaluate which weaknesses are truly resolved and which remain exposed.
```
`#adversarial-lens` `#exhaustive-search` `#red-team`

## ⚰️ 2. Pre-Mortem Autopsy
**Use for**: Before launching any major project or decision.
```text
Assume [Target] completely failed one year from now.
1. Write the post-mortem report listing all causes of failure.
2. Rank them by (Probability × Impact).
3. For the top 3 causes, specify preventive actions to take today.
4. Identify early warning signals we can monitor right now.
```
`#pre-mortem` `#exhaustive-search` `#scoring-matrix`

## 🔨 3. Extreme Reforge
**Use for**: Polishing code, writing, or products.
```text
To the standard of [World-Class Expert/Org], assuming infinite time,
improve [Target]'s [Core Metric] by 10x while cutting its [Size/Complexity] in half.
List all existing features/key points first, and verify none are lost afterward.
```
`#standard-anchoring` `#infinite-time` `#contradictory-constraints` `#order-of-magnitude` `#falsifiable`

## 🏛️ 4. Roundtable Council
**Use for**: Multi-stakeholder decisions.
```text
Convene [Role A], [Role B], [Role C], and [Role D] to review [Target].
1. Each states their biggest concern.
2. Have them challenge each other's viewpoints.
3. Highlight where all agree and where they clash most sharply.
4. Synthesize a balanced recommendation explaining the tradeoffs.
```
`#roundtable` `#steelman` `#scoring-matrix`

## 🌱 5. Zero-Base Rebuild
**Use for**: Legacy systems, bloated processes, or entrenched habits.
```text
Forget everything about how [Target] currently works.
Starting from scratch today using first principles, how would you design it?
Compare with the current version, highlight the 3 biggest gaps, and outline a migration path.
```
`#from-scratch` `#first-principles` `#mece`

## 🧪 6. Assumption Stress-Test
**Use for**: Business plans, research designs, investment theses.
```text
List every assumption [Target] depends on.
For each assumption:
- Rate its fragility (1–10)
- Give a counterexample that breaks it
- Design the cheapest experiment to test it
```
`#expose-assumptions` `#counterexample` `#falsifiable`

## 🌀 7. Three-Pass Refinement
**Use for**: Any high-stakes output.
```text
Pass 1: Complete [Task].
Pass 2: As the harshest [Domain Expert], critique Pass 1 and list every flaw.
Pass 3: Rewrite based on the critique, and tag every key claim with confidence (High/Medium/Low).
```
`#self-critique` `#iterative-push` `#confidence-tags`

## 🚪 8. Survival Mode
**Use for**: Finding the highest-leverage actions under tight constraints.
```text
Assume you have only [1/10 of the resources] and [1/10 of the time],
and you are forbidden from using [the standard approach].
To achieve [Goal], what are the only 3 things you do?
```
`#resource-deprivation` `#time-compression` `#ban-the-obvious` `#forced-tradeoff`

## 🔭 9. Time Telescope
**Use for**: Career, life, and long-term strategy.
```text
Evaluate [Decision] from 1 month, 1 year, and 10 years in the future:
How will I view this choice at each horizon?
What second-order effects are invisible today but compound over time?
```
`#future-hindsight` `#second-order-effects`

## 🧠 10. Universal Deep-Think
**Use for**: Whenever you aren't sure which lever to pick.
```text
Regarding [Problem]:
1. Ask me the 5 most important clarifying questions first
2. State the essence of the problem in one sentence
3. Propose 5 fundamentally different approaches
4. Run a pre-mortem on each approach
5. Score them and recommend one
6. Critique your own recommendation, then give the final answer with confidence tags
```
`#ask-first` `#first-principles` `#multi-option` `#pre-mortem` `#scoring-matrix` `#self-critique`
