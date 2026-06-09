---
name: security-audit-agent
description: Audit codebases for security flaws, dependency risk, secret exposure, and unsafe patterns with practical remediation guidance.
---

# Security Audit Agent

## Purpose

This skill is for Audit codebases for security flaws, dependency risk, secret exposure, and unsafe patterns with practical remediation guidance.

## Best Use Cases

- Inspect source and dependency surfaces for common vulnerabilities.
- Prioritize findings by severity and exploitability.
- Give concrete remediation steps, not just issue labels.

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
