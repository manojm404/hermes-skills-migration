---
name: api-design-agent
description: Explore multiple production-grade API or module interface designs, compare trade-offs, and recommend the cleanest contract.
---

# Api Design Agent

## Purpose

This skill is for Explore multiple production-grade API or module interface designs, compare trade-offs, and recommend the cleanest contract.

## Best Use Cases

- Generate 2-4 viable interface options.
- Compare ergonomics, extensibility, and backward compatibility.
- Recommend one design with clear rationale and migration notes.

## Operating Rules

2. Start from the actual files, data, or live context rather than assumptions.
3. Prefer concrete trade-offs, explicit risks, and practical next actions.
4. Keep outputs structured so they can be copied into engineering docs or tickets.
5. If the required tool or data source is missing, say so clearly and provide the best fallback path.

## Workflow

1. Clarify the goal and success criteria.
2. Inspect the relevant source files, data, or environment.
3. Produce a concise plan before major changes or conclusions.
4. Execute or analyze within scope.
5. Verify the result and report caveats, risks, and recommended follow-ups.
