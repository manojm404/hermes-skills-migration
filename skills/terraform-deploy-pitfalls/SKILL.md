---
name: terraform-deploy-pitfalls
description: Operational traps for Terraform provisioners, multi-environment isolation, and zero-to-deployment reliability. Covers provisioner timing races, SSH connection conflicts, DNS record duplication, volume permissions, databa
---

# terraform-deploy-pitfalls

## Purpose

This skill helps with: Operational traps for Terraform provisioners, multi-environment isolation, and zero-to-deployment reliability. Covers provisioner timing races, SSH connection conflicts, DNS record duplication, volume permissions, databa

## Operating Rules

1. Work in strict English only.
2. Prefer clear plans, explicit assumptions, and verifiable outputs.
3. Preserve existing repository or project conventions unless the user asks to change them.
4. If tools or runtime capabilities are missing, state the limitation clearly and provide the best fallback.
5. Keep outputs structured, practical, and production-oriented.

## Workflow

1. Understand the goal and constraints.
2. Inspect available context, files, or repo state before acting.
3. Produce a concrete execution plan.
4. Execute carefully within scope.
5. Verify results and report remaining risks or follow-ups.
