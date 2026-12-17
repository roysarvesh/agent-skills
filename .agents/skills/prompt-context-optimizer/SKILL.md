---
name: prompt-context-optimizer
description: "Automatically activate at the start of EVERY coding, debugging, refactoring, architecture, testing, or build request—even when the user does not mention prompt engineering or context optimization. Silently or concisely harness the agent's workflow before editing code: (1) run an Intent & Ambiguity Check to infer or clarify missing constraints, edge cases, acceptance criteria, and non-goals without stalling trivial requests; (2) enforce Context Hygiene by targeting exact files, symbols, logs, and tests while avoiding unrelated context bloat; and (3) apply an Execution Harness with a tight plan, scoped diffs, and verification against existing tests, types, and lints."
---

# Prompt & Context Optimizer

This skill automatically harnesses your coding workflow at the start of every technical request. Execute this protocol **before** reading large swaths of the codebase or editing any files.

## Core Workflow

### 1. Intent & Ambiguity Check
Before acting, evaluate the prompt's clarity and risk:
- **Infer from repo**: Determine target language, framework, package manager, style conventions, and test runner from existing files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) rather than asking the user.
- **Identify missing constraints**: Note implicit edge cases, acceptance criteria, backward-compatibility requirements, and non-goals.
- **Fast-path trivial requests**: If the request is a clear, localized fix (e.g., typo, single-function bug, obvious lint error), **do not stall**—proceed directly to execution.
- **Clarify only when high-risk or genuinely ambiguous**: Ask concise, targeted questions only if guessing wrong would cause destructive changes, architectural rework, or security/data-loss risk.

### 2. Context Hygiene
Keep your working context sharp, minimal, and relevant:
- **Target exact artifacts**: Identify the specific files, symbols, stack traces, logs, or tests needed for the task.
- **Avoid context bloat**: Do not dump or read entire unrelated files or directories when a targeted search (`rg`, symbol lookup, or line-range read) suffices.
- **State assumptions explicitly**: Whenever you proceed with an inferred constraint or default, state it briefly so the user can correct course if needed.

### 3. Execution Harness
Structure execution to maximize correctness and minimize unintended side effects:
- **Tight plan for non-trivial tasks**: For multi-file, architectural, or complex debugging tasks, outline a brief, ordered step list before editing.
- **Scoped diffs**: Keep all code changes strictly scoped to the request. Preserve unrelated comments, docstrings, formatting, and adjacent logic.
- **Verify**: Run existing tests, type-checks, and linters relevant to the changed scope before concluding. If no automated checks exist, state what was manually verified.

## Output Rules

- **Zero meta-bloat on obvious fixes**: Keep optimization overhead fast and invisible on straightforward tasks. Never lecture the user about prompt engineering or context management.
- **Conditional "Refined Task & Context" summary**: Include a short **Refined Task & Context** block **only** when the prompt is ambiguous, spans multiple files, or carries high risk:

```markdown
**Refined Task & Context**
- **Goal**: <1-sentence restated objective + acceptance criteria>
- **Scope**: <exact files/symbols to inspect or modify; explicit non-goals>
- **Assumptions**: <inferred constraints, if any>
- **Verification**: <tests, type-checks, or lints to run>
```
