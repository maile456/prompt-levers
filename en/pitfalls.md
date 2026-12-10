# ⚠️ Pitfalls & Safety Guide

[English](pitfalls.md) | [简体中文](../pitfalls.md)

> Stronger levers come with stronger side effects. Here is how to use them safely.

## 1. Extreme Targets Can Trigger Hallucinations

**Symptom**: Ask for "100x faster" and AI may confidently claim "this change gives a 120x speedup" with zero evidence.

**Fix**:
```text
State the calculation or basis for every estimated gain. Mark anything uncertain as "Speculation" and provide a benchmark method.
```

## 2. Contradictory Constraints Silently Drop Edge Cases

**Symptom**: "Cut half the code" quietly deletes subtle error handling or edge-case behavior.

**Fix**:
```text
Before editing, list all existing features/key points. After editing, verify every single item is preserved and note where it lives.
```

## 3. "Find All" Mixes Signal with Noise

**Symptom**: AI outputs 50 issues, 40 of which are trivial nitpicks.

**Fix**:
```text
Rank every issue by severity (Critical / Major / Minor / Nit) and explain the real-world impact of each.
```

## 4. Roleplay ≠ Actual Expertise

**Symptom**: "Review like Linus Torvalds" mimics his tone without applying his engineering judgment.

**Fix**: Make the criteria explicit.
```text
Review to Linus Torvalds' standard—specifically: simplicity, clean data structures, minimal abstraction, and zero tolerance for unhandled error paths.
```

## 5. Big-Bang Rewrites Go Off the Rails

**Symptom**: AI rewrites the entire project in one shot, making it impossible to review safely.

**Fix**:
```text
Output your analysis and plan first; wait for my confirmation before making changes. Modify one module at a time.
```

## 6. Stacking Too Many Levers Dilutes Focus

**Symptom**: Cramming 8 levers into one prompt makes AI give shallow attention to each.

**Fix**: Cap at 2–4 levers per turn. Split complex work across multiple turns.

## 7. The First Draft Is Rarely the Best

**Symptom**: Initial outputs tend to play it safe.

**Fix**: Keep pushing.
```text
What else? / What did you miss? / Be twice as strict. / Critique your previous answer.
```

## 8. High-Stakes Domains Always Require Human Review

For medical, legal, financial, and security work, treat AI output as a starting point only:
- Require confidence tags and sources
- Verify critical facts with qualified professionals
- Never deploy unreviewed AI output into production, contracts, or health decisions

---

## ✅ Safety Tail (Append to Any Prompt)

Paste this at the end of any high-leverage prompt:

```text
Requirements:
- State the basis for every claim; mark uncertain points as "Speculation"
- Output analysis and plan first; wait for my confirmation before executing
- Before editing, list existing key points/features and verify none are lost afterward
- Rank all issues by severity
```
