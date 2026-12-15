# AI-Assisted Testing Playbook
How I use Claude Code, GitHub Copilot, and MCP integrations in QA — with guardrails.
## Workflows
- Test-case generation from requirements, human-reviewed before execution
- Flaky-test triage: cluster failures, propose root causes, verify fixes
- Framework scaffolding and page-object generation with lint/CI gates
- Regression impact analysis from changed files
## Guardrails
- AI output is a draft; a human owns assertions and oracles
- No production data, credentials, or employer code in prompts
- Every AI-generated test must fail when the feature breaks (mutation spot-check)
- Coverage claims measured, never assumed
By Shruthi Kairamkonda — Senior QA Automation / AI Quality Engineering Architect, Dallas-Fort Worth.

[![CI](https://github.com/ShruthiKairamkonda/ai-assisted-testing/actions/workflows/ci.yml/badge.svg)](https://github.com/ShruthiKairamkonda/ai-assisted-testing/actions/workflows/ci.yml)
