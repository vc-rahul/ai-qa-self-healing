---
name: qa-self-healing
description: Detect broken locators and automatically suggest healed alternatives.
author: Rahul Ranpura
license: MIT
version: 1.0.0
tags:
  - qa
  - self-healing
  - automation
  - testing
  - ai
---

# QA Self Healing

## Overview
QA Self-Healing monitors automation failures caused by locator changes and proposes corrected selectors automatically.

Helps maintain stable automation suites.

## Capabilities

- Detect locator failures
- Compare old vs new DOM
- Suggest healed locator
- Reduce maintenance effort
- Prevent flaky tests

## Healing Strategy

- Attribute similarity matching
- Text similarity
- DOM hierarchy comparison
- Accessibility matching

## Usage

Use when:
- Tests fail after UI changes
- Elements renamed
- DOM structure updated

## Output

- Broken locator
- Root cause analysis
- Suggested healed locator
- Confidence score