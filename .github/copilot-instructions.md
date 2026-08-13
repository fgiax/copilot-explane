# Copilot Instructions

## Project focus

This repo is a personal learning playground for GitHub Copilot: experiments, prompts, short exercises, and session notes. Keep the repo small and intentionally explicit so future Copilot sessions have clear, minimal context.

## Current state

No build/test/lint scripts are present yet. Use the example commands below as templates to add real scripts when you add code or tests.

## Build, test, and lint (examples / templates)

If/when a language or framework is added, add exact commands here. Example single-test commands for common stacks:

- Node (Jest):
  - Run all tests: npm test
  - Run one test file: npx jest path/to/file.test.js
  - Run a single test name: npx jest -t "should do X"

- Python (pytest):
  - Run all: pytest
  - Run one file: pytest tests/test_module.py
  - Run one test: pytest tests/test_module.py::test_name

- Go:
  - Run all: go test ./...
  - Run one package: go test ./pkg/name
  - Run one test: go test -run TestName

- Lint/format (examples):
  - ESLint: npm run lint or npx eslint src/
  - Black (Python): black .
  - gofmt: gofmt -w .

When real commands are added, replace these templates with exact scripts and examples for running a single test or file.

## Suggested high-level structure (recommended for learning/capture)

- /exercises/ — small focused coding exercises (one per directory)
- /prompts/ — saved prompt templates and examples used with Copilot
- /notes/ — session notes, learnings, failed experiments
- /playground/ — quick throwaway scripts or sandboxes
- .gitignore — exclude session artifacts (see conventions)

Add these when convenient; they make Copilot sessions reproducible and easy to reference.

## High-level architecture (how to think about this repo)

Treat the repo as a collection of independent, small exercises rather than a monolithic app. Each exercise should include:
- problem.md (goal & constraints)
- solution/ (optional final solution code)
- test/ (optional tests used to validate behavior)

This keeps prompts concise for Copilot (open just the problem and related files) and reduces context leakage from unrelated experiments.

## Key conventions (project-specific)

- Branch naming: use copilot/<topic>-<short> for experiment branches (e.g., copilot/refactor-async).
- Commit messages: keep small, descriptive commits. Add the Co-authored-by trailer when a Copilot suggestion is accepted into a commit if you want to track AI contributions.
- Artifacts: never commit Copilot session-state or local assistant caches. Add to .gitignore:
  - .copilot/session-state/
  - files/ (if used for transient session artifacts)
- Prompt files: store prompt templates as plain text in /prompts with a short header describing when to use them.
- Tests: when adding tests, include an example command in this file that shows how to run one test file and one named test.

## How to run a Copilot session in this repo (recommended prompt workflow)

When starting a session, provide minimal, focused context:
- Open only the files relevant to the task (problem.md, the target file, and tests).
- Preface prompts with: "Context: <one-line goal>. Files open: <list>. Constraints: <list>." 

Example prompt templates to save in /prompts:
- Implement function
  "Context: Implement function X to do Y. Files open: src/module.py, tests/test_module.py. Write code, keep changes minimal, and add one unit test if missing."

- Write a single unit test
  "Context: Add a test for behavior Z. Files open: tests/test_module.py, src/module.py. Keep test focused and isolated."

- Explain code
  "Context: Explain what the function `foo` in src/foo.* does, and list 2 quick edge cases to test. Files open: src/foo.*"

- Refactor safely
  "Context: Refactor function X for readability without changing public behavior. Run/modify tests as needed. Files open: src/module.*, tests/*."

## AI assistant & other tools configs

No other assistant configs were found (CLAUDE.md, AGENTS.md, .cursorrules, etc.). If adding them, summarize key rules here so Copilot sessions can reference them.

## Related docs

- README.md — keep updated with the repo purpose and any added language/tooling commands.

---

If you want, the next step can create the recommended folders (/exercises, /prompts, /notes) and a .gitignore entry for Copilot artifacts. Also ask whether to configure any MCP servers relevant to your workflow (e.g., Playwright or test runners).
