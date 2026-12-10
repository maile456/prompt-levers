# 💻 Coding & Software Engineering

[English](01-coding.md) | [简体中文](../../domains/01-编程开发.md)

> Use for: coding, debugging, refactoring, code review, testing, and security.

## Performance Optimization
- Make this code 100x faster. First prove where the real bottleneck is with data or complexity analysis, then propose concrete solutions with estimated gains. `#order-of-magnitude` `#evidence-chain`
- If data volume grows 1,000x, which part of this code will break first? `#scale-shift`
- Without adding caching or scaling hardware, how can we make this 10x faster? `#ban-the-obvious`
- Cut memory usage to 1/10 while keeping every feature intact. `#extreme-compression` `#contradictory-constraints`
- If this endpoint must stay under 10ms P99 latency, what needs to change? `#strict-format`
- Audit performance risks exhaustively across CPU, memory, I/O, network, and locks. `#exhaustive-search` `#mece`
- Provide a reproducible benchmark plan for every optimization so gains can be verified before and after. `#falsifiable`

## Simplification & Refactoring
- Delete half the code while preserving all functionality. List every existing feature first, then verify each one afterward. `#contradictory-constraints` `#falsifiable`
- Remove all third-party dependencies—can this still work? Which dependencies are genuinely necessary? `#resource-deprivation`
- Which abstractions here are unnecessary, and where is an abstraction missing? `#exhaustive-search`
- Refactor this module so a new engineer can understand it completely in 10 minutes. `#novice-lens` `#time-compression`
- If you were writing this module from scratch today, how would you design it? What are the 3 biggest gaps compared to the current version? `#from-scratch`
- Rewrite this using only the standard library in as few lines as possible without hurting readability. `#resource-deprivation` `#extreme-compression`

## Debugging & Robustness
- Find every potential edge case and logic flaw. `#exhaustive-search`
- List every input that could make this function crash, return wrong results, or hang. `#exhaustive-search` `#counterexample`
- Do not fix it yet. List all possible root causes ranked by probability, and explain how to test each one. `#multi-option` `#falsifiable`
- Ask "why" 5 times on this bug to reach the true root cause instead of patching a symptom. `#root-cause`
- Once this bug is fixed, where else in the codebase does the same class of bug exist? `#exhaustive-search` `#second-order-effects`
- Under high concurrency, what race conditions, deadlocks, or data corruption can happen here? `#scale-shift` `#exhaustive-search`
- What happens if the network, disk, database, or third-party APIs fail, stall, or return corrupted data? `#inversion` `#mece`

## Security
- You are a top security researcher given 24 hours to break this system. How do you attack it? `#adversarial-lens`
- Assume an attacker controls every user input. Where does this break? `#adversarial-lens` `#exhaustive-search`
- Audit this code against OWASP Top 10, marking each item Safe / At Risk / N/A with justification. `#exhaustive-search` `#evidence-chain`
- Trace every sensitive data flow and mark every potential leak point. `#exhaustive-search`
- How do we ensure user data stays safe even if the entire database is leaked? `#zero-out`

## Testing
- Write the test cases most likely to expose hidden bugs in this code. `#adversarial-lens`
- If you can only write 5 tests, which 5 cover the highest risk? `#forced-tradeoff`
- Which tests here test implementation details instead of behavior? `#self-critique`
- Design property-based tests to uncover hidden counterexamples. `#counterexample`
- If every test in this suite passes, what bugs could still slip through? `#inversion`

## Code Review & Craftsmanship
- Polish this project to the standard of a world-class engineer. `#standard-anchoring`
- Review this code as Linus Torvalds—do not hold back. `#standard-anchoring` `#adversarial-lens`
- Review systematically in priority order: Correctness > Security > Maintainability > Performance > Style. `#mece`
- If this code were open-sourced tomorrow for the world to scrutinize, what still needs to be fixed? `#standard-anchoring`
- Now critique your own review: which comments are nitpicks and which are real risks? `#self-critique`

## 🔥 Signature Combo
```text
To the standard of a world-class engineer (#standard-anchoring), assuming infinite time (#infinite-time),
find every edge case, security flaw, and performance bottleneck in this project (#exhaustive-search),
ranked by severity. Then fix them while cutting the codebase in half (#contradictory-constraints).
Attach a verification method to every change (#falsifiable).
Output your analysis and plan first; wait for my confirmation before editing code.
```
