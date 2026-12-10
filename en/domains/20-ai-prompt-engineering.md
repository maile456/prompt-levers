# 🤖 AI & Prompt Engineering

[English](20-ai-prompt-engineering.md) | [简体中文](../../domains/20-AI与提示词工程.md)

> Use for: prompt crafting, AI apps, agent design, and LLM evaluation.

## Prompt Optimization
- Make this prompt 10x more effective. Diagnose its current flaws first, then rewrite it. `#order-of-magnitude`
- Cut this prompt's token length in half while matching or beating its output quality. `#contradictory-constraints`
- You are an adversarial LLM trying to misinterpret this prompt—how can you twist it? `#adversarial-lens`
- List every ambiguity and underspecified instruction in this prompt. `#exhaustive-search`
- Which hidden assumptions in this prompt does the model have no way of knowing? `#expose-assumptions`
- Write 5 fundamentally different versions of this prompt and state when each shines. `#multi-option`

## AI Applications
- List every malicious or edge-case user input that could break this AI app (jailbreaks, prompt injection, adversarial inputs). `#adversarial-lens` `#exhaustive-search`
- If the model hallucinates here, what downstream harm happens—and how do we drive that risk to zero? `#second-order-effects` `#zero-out`
- If frontier models get 10x smarter next year, which parts of this app become obsolete? `#future-hindsight`
- Can this problem be solved without AI at all? Which parts genuinely require an LLM? `#ban-the-obvious` `#first-principles`

## Agent Design
- Where is this agent most likely to enter an infinite loop or drift off-goal? `#pre-mortem`
- Cut the agent's tool count in half without reducing its capability. `#contradictory-constraints`
- Design an evaluation suite that truly measures this agent's real-world failure boundary. `#falsifiable`

## Meta-Prompting
- Before writing the prompt, ask me 5 clarifying questions so you can craft the strongest version. `#ask-first`
- Write a prompt for this task, critique it ruthlessly, and revise—repeat for 3 rounds. `#self-critique` `#iterative-push`
- Pick the 3 best levers from the Lever Catalog for this task and combine them into one prompt. `#multi-option`

## 🔥 Signature Combo
```text
Here is my prompt: [Prompt].
First play a model trying to deliberately misinterpret it, exposing every ambiguity and loophole (#adversarial-lens #exhaustive-search).
Rewrite it in half the words (#contradictory-constraints),
then design 5 test inputs to prove the new version actually outperforms the old one (#falsifiable).
```
