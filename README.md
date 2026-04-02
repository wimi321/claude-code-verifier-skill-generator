# Verifier Skill Generator

[![Repo](https://img.shields.io/badge/github-verifier-skill-generator-skill-181717?logo=github)](https://github.com/wimi321/verifier-skill-generator-skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Collection](https://img.shields.io/badge/collection-claude--code--skills--extract-blue)](https://github.com/wimi321/claude-code-skills-extract)

Use when a project needs one or more verifier skills for web, CLI, or API runtime checks that the Verify agent can discover automatically.

English | [简体中文](./README.zh-CN.md)

## Why This Skill Exists

Verifier Skill Generator packages a reusable Claude Code workflow as a standalone public skill repository. It is designed for agent teams that want a well-documented, installable, and maintainable capability rather than an internal prompt fragment.

## Highlights

- Focused, reusable workflow with a clear trigger boundary
- Standalone skill root that works well in agent workspaces
- Agent metadata in `agents/openai.yaml`
- Public provenance back to the extracted Claude Code source
- Bilingual documentation for English and Chinese readers

## What It Is Good At

- Generate project-specific verifier skills
- Running the workflow described in `SKILL.md` with explicit boundaries
- Producing repeatable outputs for operators and agent runtimes

## Example Requests

- Generate verifier skills for this frontend and API.
- Inspect the project and create runtime verifier skills the Verify agent can find.

## Workflow

1. Detect project areas and application types.
2. Decide whether each area needs web, CLI, or API verification.
3. Identify available automation tools and setup gaps.
4. Ask only the project-specific questions needed to finalize each verifier.
5. Generate verifier skill folders in the repo so verification can be repeated later.

## Inputs

- Project layout
- Detected stacks
- Verification tooling availability

## Outputs

- One or more verifier skill folders
- Project-specific setup guidance

## Success Criteria

- Relevant project areas were detected correctly.
- Generated verifiers match web, CLI, or API needs.
- Each verifier is discoverable and reusable.

## Non-Goals

- Unit-test-only verification setup
- Generic verifier templates with no project specifics

## Installation

### Use as a standalone skill

Clone this repository and place the repository root in a compatible skill directory.

### Use from a larger collection

This skill is also included in the parent collection:

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## Repository Layout

- `SKILL.md`: canonical skill instructions
- `README.md`: English project overview
- `README.zh-CN.md`: Simplified Chinese project overview
- `agents/openai.yaml`: UI-facing metadata for agent runtimes
- `references/`: provenance and support notes
- `LICENSE`: repository license

## Provenance

Derived from `src/commands/init-verifiers.ts`.

## Related Projects

- Parent collection: [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- GitHub repository: [verifier-skill-generator-skill](https://github.com/wimi321/verifier-skill-generator-skill)
