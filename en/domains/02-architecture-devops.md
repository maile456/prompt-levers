# 🏗️ Architecture & DevOps

[English](02-architecture-devops.md) | [简体中文](../../domains/02-架构与运维.md)

> Use for: system design, tech stack selection, DevOps, SRE, databases, and cloud cost.

## System Architecture
- Assume you have infinite time—re-evaluate the entire technical architecture from the ground up. `#infinite-time`
- If traffic grows 100x, in what order will bottlenecks hit this architecture? `#scale-shift` `#order-of-magnitude`
- Propose 3 fundamentally different architectures (e.g. monolith, microservices, serverless) and score them on complexity, cost, scalability, and team fit. `#multi-option` `#scoring-matrix`
- Which architectural decision here is most likely to cause regret 2 years from now? `#future-hindsight`
- Which complexity here is inherent to the business, and which did we invent ourselves? `#first-principles`
- Cut the number of services in half without reducing scalability. `#contradictory-constraints`
- List every hidden assumption in this architecture (e.g. "network is reliable", "clocks stay synced") and identify the most fragile one. `#expose-assumptions`

## Tech Selection
- Review this tech choice as CTO, frontline engineer, SRE, and finance lead—have them debate and synthesize a verdict. `#roundtable`
- Present the strongest possible argument against this technology choice. `#steelman`
- If this library or framework is abandoned in 5 years, what is our exit path? `#future-hindsight` `#inversion`
- Ignore hype and trends: what is the most boring, reliable choice here? `#ban-the-obvious`

## Reliability / SRE
- Assume the entire system goes down at 3 AM tomorrow. Write the incident post-mortem. `#pre-mortem`
- List every single point of failure. `#exhaustive-search`
- How do we achieve zero-downtime releases and zero-manual-intervention recovery? `#zero-out`
- Design a chaos engineering suite to prove how the system behaves under failure. `#inversion` `#falsifiable`
- If you could only add one monitoring metric, which one? `#forced-tradeoff`

## Databases
- At 10 billion rows, how will this schema and these queries behave? `#scale-shift`
- List every scenario that could cause data inconsistency. `#exhaustive-search`
- If the primary database is completely lost, what is the worst-case data loss? How do we drive data loss to zero? `#inversion` `#zero-out`

## Cloud Cost
- Cut the cloud bill by 70% without degrading SLA. `#order-of-magnitude` `#contradictory-constraints`
- Trace every dollar spent and list what delivers zero value. `#exhaustive-search`
- If infrastructure budget were cut to 1/10, how would you redesign the system? `#resource-deprivation`

## DevOps
- Shrink commit-to-production time to under 5 minutes. `#time-compression`
- What must change so a new engineer can safely deploy to production on Day 1? `#novice-lens` `#time-compression`

## 🔥 Signature Combo
```text
Assume one year from now this system had to be rewritten from scratch due to architectural failure (#pre-mortem).
To a principal architect's standard (#standard-anchoring), write the post-mortem listing every flawed design choice (#exhaustive-search).
Then, starting from scratch today (#from-scratch), name the 3 most critical decisions you would make differently.
Tag every claim with confidence (#confidence-tags).
```
