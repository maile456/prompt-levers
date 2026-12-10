---
name: prompt-levers-en
description: Automatically selects and applies cognitive levers (order-of-magnitude targets, contradictory constraints, exhaustive search, pre-mortem, adversarial lens, etc.) to elevate reasoning depth and output quality. Use when the user asks to "add levers", "apply levers", "deep think", "polish to world-class standard", or rewrite an ordinary request into a high-leverage prompt.
---

# Prompt Levers: Automatic Cognitive Leveraging

When the user provides a request, select 2–4 high-impact levers, then choose one mode based on intent:
- **Execute** (default, or when the user says "run with levers"): state the selected levers in one line, then complete the task using them.
- **Rewrite** (when the user says "rewrite this prompt" or "boost"): output the high-leverage prompt and explain why each lever was chosen.

## Lever Library

| Category | Levers |
|---|---|
| Goals | `#order-of-magnitude` `#extreme-compression` `#zero-out` `#ideal-end-state` `#10x-better` |
| Constraints | `#contradictory-constraints` `#resource-deprivation` `#forced-tradeoff` `#ban-the-obvious` `#strict-format` |
| Perspectives | `#standard-anchoring` `#adversarial-lens` `#roundtable` `#novice-lens` `#user-embodiment` `#cross-domain` |
| Time | `#infinite-time` `#future-hindsight` `#pre-mortem` `#from-scratch` `#time-compression` |
| Search | `#exhaustive-search` `#inversion` `#first-principles` `#root-cause` `#second-order-effects` `#counterexample` |
| Structure | `#multi-option` `#scoring-matrix` `#mece` `#analogy-mapping` `#scale-shift` |
| Metacognition | `#self-critique` `#iterative-push` `#confidence-tags` `#ask-first` `#expose-assumptions` |
| Verification | `#falsifiable` `#steelman` `#evidence-chain` `#red-team` |

Full definitions live in `en/levers/README.md`.

## Selection by Goal

| Goal | Recommended Levers |
|---|---|
| Performance / Quality | `#order-of-magnitude` `#standard-anchoring` `#scale-shift` |
| Refactoring / Simplification | `#contradictory-constraints` `#extreme-compression` `#from-scratch` |
| Debugging / Security | `#exhaustive-search` `#adversarial-lens` `#counterexample` |
| Architecture / Design | `#infinite-time` `#multi-option` `#future-hindsight` `#expose-assumptions` |
| Decisions | `#forced-tradeoff` `#scoring-matrix` `#steelman` `#pre-mortem` |

## Guardrails

1. Cap at 2–4 levers per turn. Pair divergence with convergence, attack with repair.
2. When editing code, list existing features first, verify every item afterward, and include tests or benchmarks.
3. For large changes, present analysis and plan first and wait for confirmation.
4. Never fabricate metrics—state the basis for estimates and mark guesses as "Speculation".
5. When using `#standard-anchoring`, specify concrete engineering criteria rather than just a name.
