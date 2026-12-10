# 📊 Data Analysis

[English](09-data-analysis.md) | [简体中文](../../domains/09-数据分析.md)

> Use for: analytics reports, KPI trees, A/B testing, statistical inference, and BI.

## Auditing Conclusions
- Find every way this dataset could mislead us (survivorship bias, Simpson's paradox, sampling bias, confounders, etc.). `#exhaustive-search`
- If this conclusion is wrong, what is the most likely reason? `#inversion` `#counterexample`
- Is this correlation or causation? What would actually prove causality? `#falsifiable`
- You are a peer reviewer notorious for catching statistical flaws—audit this analysis. `#adversarial-lens` `#standard-anchoring`
- Tag every conclusion with confidence level and exact supporting evidence. `#confidence-tags` `#evidence-chain`

## Metrics & KPIs
- If you could only watch one metric to judge business health, which one? `#forced-tradeoff`
- Break this north-star metric into a MECE tree of actionable driver metrics. `#mece`
- If the team gamed this KPI ruthlessly, what unintended consequences would follow? `#inversion` `#second-order-effects`
- List every blind spot of this metric framework. `#exhaustive-search`

## Methodology
- Analyze this question with 3 completely different methods and check whether they converge. `#multi-option`
- If the dataset were 1/100x or 100x larger, would this method still hold? `#scale-shift`
- Before analyzing, ask me 5 key questions about the business context. `#ask-first`

## A/B Testing
- List every flaw in this experiment design that could invalidate the result. `#exhaustive-search`
- The experiment was statistically significant, yet the lift vanished after launch—list all possible causes. `#pre-mortem`

## Communication
- Compress this 20-page analysis into a single chart an executive can act on immediately. `#extreme-compression`
- Explain this conclusion and its caveats to a non-technical stakeholder. `#novice-lens`

## 🔥 Signature Combo
```text
You are a reviewer famous for catching statistical errors (#adversarial-lens).
Find every way this analysis could mislead (#exhaustive-search), expose all hidden assumptions (#expose-assumptions),
and give counterexample scenarios that overturn the core claim (#counterexample).
Then deliver revised conclusions with confidence tags (#confidence-tags) and verification steps (#falsifiable).
```
