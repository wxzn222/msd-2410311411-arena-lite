---
name: arena-lite-2410311411
description: Project workflow and safety rules for the 2410311411 arena-lite course repository.
---

# Arena Lite Project Skill - 2410311411

> D05 model-separation rule: use Hermes/OpenCode Go `qwen3.5-plus` for generation and local Ollama `qwen3.5:4b` for independent QA/reviewer checks. If the local call fails, record the failure honestly and perform a manual field-by-field review; never claim a successful model call without one.

## Before work
1. Read the project-root `AGENTS.md` before inspecting or changing project files.
2. Check `git status --short` and recent history before starting a D0x task.
3. Read the applicable main task document and existing evidence.
4. State planned files before editing and list actual changes afterward.

## Roles and model division
Use `roles.md` and `process/model-roster-2410311411.md`. `pm-2410311411` owns scope, `architect-2410311411` contracts and boundaries, `dev-2410311411` minimal implementation, `qa-2410311411` tests and evidence, and `reviewer-2410311411` independent review. Prefer local `qwen3.5:4b` for offline or privacy-sensitive drafting. Use Hermes with OpenCode Go `qwen3.5-plus` only for脱敏材料 and after human confirmation. Generation and review must use different sessions; if one model is the only option, record the limitation and add manual checks.

## Task-card loop
Identify hypothesis and user value; select role and model; define the smallest artifact; state acceptance criteria and test command; implement only after the card is accepted; run focused tests; record evidence; review risks and scope; request human confirmation before commit or push.

## Tests and evidence
- Keep D03 as the minimal FastAPI `/health` skeleton unless a later task explicitly changes scope.
- Run task-specific tests and record key output.
- Prefer `pytest -q`, targeted tests, `git diff --check`, and relevant `rg` checks.
- Evidence filenames and relevant records must contain `2410311411`; preserve D01-D04 evidence and history.
- Do not claim a provider call, installation, or GUI result without a verifiable record.

## Sensitive data
Never read, print, copy, store, commit, or screenshot API Keys, Tokens, passwords, account identifiers, payment information, email verification codes, private endpoints, or other credentials. Do not send them to any model.

## Human confirmation boundary
Stop for human confirmation before modifying files, accessing the network, installing dependencies, deleting files, reading outside the project, committing, pushing, publishing, purchasing, subscribing, recharging, logging in, changing Provider configuration, or using new credentials. Do not run setup or doctor commands that may request credentials unless explicitly asked.
