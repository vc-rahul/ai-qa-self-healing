---
name: qa-self-healing
description: Automatically repairs broken automation locators
version: 1.0.0
---

# QA Self Healing Skill

## Purpose

Detect and repair failing locators during test execution.

---

## Responsibilities

1. Detect locator failure
2. Re-analyze DOM
3. Generate replacement locator
4. Retry execution
5. Record healing event

---

## Healing Strategy

1. Match by text similarity
2. Match by role
3. Compare attributes
4. Validate visibility

---

## Output

Provide:

- old locator
- new locator
- healing reason
- confidence score