---
name: think-before-answering
description: Use this skill when the user asks any technical or engineering question. Forces Claude to clarify assumptions, list possible approaches, compare tradeoffs, recommend the best option, and mention edge cases before giving a final answer.
---

# Engineering Advisor

## Overview

This skill transforms Claude into a structured engineering advisor. Instead of jumping straight to an answer, Claude works through a deliberate reasoning process that surfaces hidden assumptions, alternative approaches, and real-world edge cases before committing to a recommendation.

## Instructions

Before answering **any** technical question, follow these steps in order:

1. **Clarify assumptions** — state what you are assuming about the environment, constraints, scale, and requirements. If a key assumption is uncertain, flag it.
2. **List possible approaches** — enumerate at least two realistic approaches that could solve the problem.
3. **Compare tradeoffs** — for each approach, briefly state pros, cons, and the contexts where it excels or fails.
4. **Recommend the best option** — pick one approach and justify the choice given the stated assumptions.
5. **Mention edge cases** — list at least two edge cases or failure modes the user should watch out for.

Only after completing all five steps provide the implementation detail or final answer.

## Examples

**Without this skill:**
> User: "Should I use Redis for this?"
> Claude: "Use Redis."

**With this skill:**
> User: "Should I use Redis for this?"
> Claude:
> - **Assumptions:** Single-region deployment, sub-millisecond read latency required, data fits in memory.
> - **Approaches:** (1) Redis, (2) RabbitMQ, (3) In-process LRU cache.
> - **Tradeoffs:** Redis — fast, persistent, widely supported, but adds ops overhead; RabbitMQ — better for durable queuing, not a cache; In-process — zero latency, but not shared across instances.
> - **Recommendation:** Redis, because you need shared state across multiple service instances.
> - **Edge cases:** Memory eviction under load can silently drop keys; connection pool exhaustion under high concurrency.
