# 🎨 UI / UX Design

[English](04-ui-ux.md) | [简体中文](../../domains/04-UI-UX设计.md)

> Use for: interface design, interaction flows, usability, design reviews, and design systems.

## Efficiency & Clarity
- Cut the clicks required for the core task to 1/3. `#extreme-compression`
- Remove half the elements on this screen without losing information clarity. `#contradictory-constraints`
- If a user looks at this screen for only 3 seconds, what will they understand? `#time-compression`
- Without using any explanatory text, how can the user immediately know what to do next? `#ban-the-obvious`
- How do we make first-time use require zero onboarding tutorials? `#zero-out`

## Usability Audit
- Find every moment where a new user hesitates, gets confused, or drops off. `#exhaustive-search`
- Check every empty state, error state, loading state, and extreme data case (huge text, 0 items, 100,000 items). `#exhaustive-search` `#scale-shift`
- Walk through this flow in first person as a visually impaired, color-blind, or one-handed mobile user. `#user-embodiment`
- Audit accessibility systematically against WCAG guidelines. `#exhaustive-search`
- List every place where a user is likely to make an accidental error. `#inversion`

## Craft & Aesthetics
- Polish this screen to the standard of Apple's design team. `#standard-anchoring`
- Measure this design against Dieter Rams' 10 Principles of Good Design—where does it fall short? `#standard-anchoring` `#exhaustive-search`
- How would a game designer redesign this flow to improve feedback and delight? `#cross-domain`

## Exploration & Critique
- Propose 3 fundamentally different layouts and compare their tradeoffs. `#multi-option`
- Review this design as designer, engineer, PM, and real user. `#roundtable`
- What user complaints is this design most likely to trigger after launch? `#pre-mortem`

## Design Systems
- Cut the number of components in half while still covering every existing use case. `#contradictory-constraints`
- If the product grows 10x in scope, where will this design system break down? `#scale-shift`

## 🔥 Signature Combo
```text
You are a first-time user opening this app (#user-embodiment). Narrate your inner monologue step by step,
marking every moment of hesitation, confusion, or urge to quit (#exhaustive-search).
Then, to Apple's design standard (#standard-anchoring), redesign the flow in half the steps (#contradictory-constraints).
```
