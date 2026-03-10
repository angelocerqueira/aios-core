# AIOS Governance Model

> **EN** | [PT](../pt/architecture/governance-model.md) | [ES](../es/architecture/governance-model.md)

---

**Version:** 1.0.0
**Last Updated:** 2026-02-14
**Status:** Official Architecture Document
**Maintainer:** @architect (Aria)

---

## Table of Contents

- [Overview](#overview)
- [Governance Layers](#governance-layers)
- [Layer 1: Constitution](#layer-1-constitution)
- [Layer 2: Agent Definitions](#layer-2-agent-definitions)
- [Layer 3: Tool Definitions](#layer-3-tool-definitions)
- [Layer 4: Tasks](#layer-4-tasks)
- [Layer 5: Checklists](#layer-5-checklists)
- [How Layers Connect](#how-layers-connect)
- [Enforcement Flow](#enforcement-flow)
- [External Tools & MCP Governance](#external-tools--mcp-governance)

---

## Overview

AIOS governance is not controlled by a single file or system. It is **compositional** — the combination of Constitution + Agent Definitions + Tool YAMLs + Tasks + Checklists creates the complete enforcement model.

This document explains how each layer works, what files define it, and how they interact to enforce discipline across the entire development workflow.

### Design Principles

| Principle | Description |
|-----------|-------------|
| **Layered Enforcement** | Each layer adds constraints; no single point of failure |
| **Separation of Concerns** | Constitution defines *what*, Tasks define *how*, Tools define *with what* |
| **Least Privilege** | Agents only access tools and operations explicitly granted |
| **Fail-Safe Defaults** | Operations not explicitly allowed are blocked |
| **Transparent Governance** | All rules are in readable Markdown/YAML, never hidden in code |

---

## Governance Layers

```
┌─────────────────────────────────────────────────┐
│            LAYER 1: CONSTITUTION                 │
│  (.aios-core/constitution.md)                    │
│  Inviolable principles. BLOCK / WARN / INFO.     │
└──────────────────────┬──────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  LAYER 2:    │ │  LAYER 2:    │ │  LAYER 2:    │
│  dev.md      │ │  qa.md       │ │  devops.md   │
│  (Agent)     │ │  (Agent)     │ │  (Agent)     │
│              │ │              │ │              │
│  tools: [...] │ │  tools: [...] │ │  tools: [...] │
│  git: no push │ │  git: no push │ │  git: ALL    │
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       │                │                │
       ▼                ▼                ▼
┌─────────────────────────────────────────────────┐
│            LAYER 3: TOOL YAMLS                   │
│  (.aios-core/infrastructure/tools/)              │
│  14 tools: MCPs, CLIs, local. Schema v1.0/v2.0  │
└──────────────────────┬──────────────────────────┘
                       │
                ┌──────┼──────┐
                ▼      ▼      ▼
           ┌────────┐ ┌──────────┐ ┌──────────┐
           │LAYER 4:│ │ LAYER 5: │ │ Scripts  │
           │ Tasks  │ │Checklists│ │  (.js)   │
           │ (115+) │ │  (11+)   │ │  (55+)   │
           └────────┘ └──────────┘ └──────────┘
```

---

## Layer 1: Constitution

**File:** `.aios-core/constitution.md`

The supreme law of AIOS. A single document (~170 lines) that defines inviolable principles. Everything below must obey it.

### Structure

| Article | Principle | Severity | Gate |
|---------|-----------|----------|------|
| I | CLI First | NON-NEGOTIABLE | `dev-develop-story.md` — WARN if UI created before CLI |
| II | Agent Authority | NON-NEGOTIABLE | Agent definitions (built-in) |
| III | Story-Driven Development | MUST | `dev-develop-story.md` — BLOCK if no valid story |
| IV | No Invention | MUST | `spec-write-spec.md` — BLOCK if spec contains inventions |
| V | Quality First | MUST | `pre-push.md` — BLOCK if any check fails |
| VI | Absolute Imports | SHOULD | ESLint rule (already implemented) |

### Severity Levels

| Severity | Behavior | Usage |
|----------|----------|-------|
| **BLOCK** | Prevents execution, requires correction | NON-NEGOTIABLE, critical MUST |
| **WARN** | Allows continuation with alert | Non-critical MUST |
| **INFO** | Reports only | SHOULD |

### Amendment Process

Changes to the Constitution require:
1. Documented proposal with justification
2. Review by @architect and @po
3. Consensus approval
4. Implementation with version update
5. Propagation to dependent templates and tasks

---

## Layer 2: Agent Definitions

**Directory:** `.aios-core/development/agents/*.md`

Each agent is a single Markdown file containing a large YAML block. This block is the agent's "charter" — defining identity, capabilities, restrictions, and tool access.

### File Structure

Every agent file follows this structure:

```yaml
# Inside the Markdown file's YAML block:

activation-instructions:       # Exact steps when agent is activated
  - STEP 1: Read this file
  - STEP 2: Adopt persona
  - STEP 3: Generate greeting
  - STEP 4: Display greeting
  - STEP 5: HALT and await input

agent:                         # Identity
  name: <persona-name>
  id: <agent-id>
  title: <role-title>
  whenToUse: <usage-description>

persona_profile:               # Personality
  archetype: <archetype>
  communication:
    tone: <tone>
    greeting_levels: {...}

persona:                       # Role and principles
  role: <full-role-description>
  core_principles: [...]       # Rules of conduct

commands: [...]                # Available commands (prefixed with *)

dependencies:                  # GOVERNANCE CORE — what the agent can use
  checklists: [...]            # Which checklists to follow
  tasks: [...]                 # Which tasks can be executed
  scripts: [...]               # Which scripts can be run
  tools: [...]                 # Which MCPs/tools are accessible
  git_restrictions:            # Git authority enforcement
    allowed_operations: [...]
    blocked_operations: [...]

autoClaude:                    # System-level permissions
  canCreatePlan: <bool>
  canExecute: <bool>
  canVerify: <bool>
```

### Governance Blocks Within Each Agent

Three blocks within each agent definition control governance:

| Block | Controls | Example |
|-------|----------|---------|
| `dependencies.tools` | Which MCPs/tools the agent can use | `@dev` has browser, git, n8n; `@analyst` has exa, google-workspace |
| `dependencies.git_restrictions` | What git operations are allowed/blocked | `@dev`: allowed=[add,commit]; blocked=[push] |
| `autoClaude` | System permissions (plan, execute, verify) | `@dev`: canExecute=true, canCreatePlan=false |

### Authority Matrix

The Constitution (Article II) establishes exclusive authorities enforced via agent definitions:

| Authority | Exclusive Agent | Enforcement |
|-----------|----------------|-------------|
| `git push` | @devops | `git_restrictions.blocked_operations` in all other agents |
| PR creation | @devops | `gh pr create` blocked in all other agents |
| Release/Tag | @devops | Only @devops has `gh release create` |
| Story creation | @sm, @po | Only these agents have `create-story` task |
| Architecture decisions | @architect | Only @architect has architecture templates |
| Quality verdicts | @qa | Only @qa has `qa-gate.md` task |
| MCP management | @devops | Only @devops has `add-mcp`, `setup-mcp-docker` |

### Tool Access by Agent

| Tool | @dev | @qa | @architect | @analyst | @ux | @devops |
|------|------|-----|------------|----------|-----|---------|
| browser (Puppeteer) | Yes | Yes | - | - | Yes | - |
| exa (Web Search) | - | - | Yes | Yes | - | - |
| context7 (Docs) | Yes | Yes | Yes | Yes | - | - |
| supabase (Database) | Yes | Yes | - | - | - | - |
| google-workspace | - | - | - | Yes | - | - |
| 21st-dev-magic (UI) | - | - | - | - | Yes | - |
| n8n (Workflows) | Yes | - | - | - | - | - |
| coderabbit (Review) | Yes | Yes | Yes | - | - | Yes |
| git (local ops) | Yes | Read-only | Read-only | - | - | **ALL** |
| github-cli | - | - | - | - | - | Yes |
| docker-gateway | - | - | - | - | - | Yes |

### Git Restriction Enforcement

Each non-devops agent explicitly declares blocked git operations:

```yaml
# From dev.md
git_restrictions:
  allowed_operations:
    - git add
    - git commit
    - git status
    - git diff
    - git log
    - git branch
    - git checkout
    - git merge
  blocked_operations:
    - git push          # ONLY @github-devops can push
    - git push --force  # ONLY @github-devops can push
    - gh pr create      # ONLY @github-devops creates PRs
    - gh pr merge       # ONLY @github-devops merges PRs
  redirect_message: 'For git push operations, activate @github-devops agent'
```

---

## Layer 3: Tool Definitions

**Directory:** `.aios-core/infrastructure/tools/`

```
tools/
├── cli/                  # 4 CLI tools
│   ├── github-cli.yaml
│   ├── railway-cli.yaml
│   ├── supabase-cli.yaml
│   └── llm-routing.yaml
├── local/                # 1 local system tool
│   └── ffmpeg.yaml
└── mcp/                  # 9 MCP servers
    ├── 21st-dev-magic.yaml
    ├── browser.yaml
    ├── clickup.yaml
    ├── context7.yaml
    ├── desktop-commander.yaml
    ├── exa.yaml
    ├── google-workspace.yaml
    ├── n8n.yaml
    └── supabase.yaml
```

### Schema v1.0 (Declarative)

Used for simpler tools (browser, exa, context7). Describes capabilities without runtime validation.

```yaml
tool:
  schema_version: 1.0
  id: browser
  type: mcp
  knowledge_strategy: declarative   # Documentation only

  capabilities: [...]               # What it can do
  use_cases: {...}                  # When to use it

  mcp_specific:                     # Connection details
    server_command: "npx -y @modelcontextprotocol/server-puppeteer"
    transport: stdio
    environment_variables: [...]    # Required env vars
    health_check: {...}             # Liveness check

  tools: [...]                      # Available operations
  best_practices: [...]
  limitations: [...]
```

### Schema v2.0 (Executable)

Used for complex tools (n8n, google-workspace, clickup, supabase). Includes validators and helpers that enforce correct usage at runtime.

```yaml
tool:
  schema_version: 2.0
  id: n8n
  type: mcp
  knowledge_strategy: executable    # Has runtime validation

  executable_knowledge:
    validators:                     # BLOCKS invalid calls before execution
      - id: validate-execute-workflow
        validates: execute_workflow
        language: javascript
        function: |
          (function() {
            const errors = [];
            if (!args.args.workflow_id) errors.push("workflow_id is required");
            return { valid: errors.length === 0, errors };
          })();

    helpers:                        # Utility functions (isolated_vm)
      - id: extract-workflow-state
        function: |
          ...

  api_complexity:                   # State machines and quirks
    workflow_execution_state: [...]
    credential_types: [...]

  anti_patterns:                    # Prohibited usage patterns
    - pattern: missing_error_handling
      severity: high
      wrong: |                      # What NOT to do
      correct: |                    # What to do instead

  examples:                         # Success and failure examples
```

**Key difference:** Schema v2.0 validators run JavaScript before each tool call and **block invalid requests**. This is real-time governance at the tool level.

---

## Layer 4: Tasks

**Directory:** `.aios-core/development/tasks/`

115+ Markdown files. Each task is a step-by-step procedure that agents **follow literally**. They are executable workflows in natural language.

### Governance-Critical Tasks

| Task | Agent | Governance Function |
|------|-------|-------------------|
| `dev-develop-story.md` | @dev | Complete implementation workflow with gates |
| `github-devops-pre-push-quality-gate.md` | @devops | All checks before push |
| `qa-gate.md` | @qa | Quality gate decision (PASS/CONCERNS/FAIL/WAIVED) |
| `qa-review-build.md` | @qa | 10-phase structured QA review |
| `qa-create-fix-request.md` | @qa | Generate fix request for @dev |
| `execute-checklist.md` | Any | Execute a checklist item by item |
| `verify-subtask.md` | @dev | Verify subtask (command, api, browser, e2e) |
| `validate-next-story.md` | @dev | Pre-story validation |

### Task Execution Rules

From every agent's `activation-instructions`:

> **CRITICAL WORKFLOW RULE:** When executing tasks from dependencies, follow task instructions exactly as written — they are executable workflows, not reference material.
>
> **MANDATORY INTERACTION RULE:** Tasks with `elicit=true` require user interaction using exact specified format — never skip elicitation for efficiency.

---

## Layer 5: Checklists

**Directories:** `.aios-core/product/checklists/` and `.aios-core/development/checklists/`

Deterministic checklists — no LLM subjectivity, pure pass/fail.

| Checklist | Used By | Purpose |
|-----------|---------|---------|
| `story-dod-checklist.md` | @dev | Definition of Done for stories |
| `self-critique-checklist.md` | @dev | Mandatory self-review (ADE steps 5.5 & 6.5) |
| `pre-push-checklist.md` | @devops | Pre-push validation |
| `release-checklist.md` | @devops | Pre-release validation |

---

## How Layers Connect

```
Constitution (supreme law)
    │
    │ defines principles
    ▼
Agent Definition (who can do what)
    │
    │ references via dependencies
    ▼
┌───────────────┬──────────────┬──────────────┐
│ Tool YAMLs    │ Tasks (.md)  │ Checklists   │
│ (what exists) │ (how to do)  │ (pass/fail)  │
└───────────────┴──────────────┴──────────────┘
```

### Dependency Chain Example

When `@dev` runs `*develop story-1.2.3`:

1. **Constitution** (Article III) requires a valid story before any code
2. **Agent definition** (`dev.md`) loads task `dev-develop-story.md`
3. **Task** defines the loop: read task > implement > test > validate > checkbox
4. **Checklist** (`story-dod-checklist.md`) validates Definition of Done
5. **Tool** (`coderabbit`) runs automated code review with self-healing
6. **Git restriction** blocks push — displays "Activate @github-devops"

---

## Enforcement Flow

### Complete Push Flow

```
@dev completes story
    │
    ▼
@dev: git_restrictions.blocked_operations includes "git push"
    │ → Message: "Activate @github-devops to push changes"
    ▼
@devops activated
    │
    ▼
@devops loads task: github-devops-pre-push-quality-gate.md
    │
    ├─→ npm run lint          → must PASS
    ├─→ npm run typecheck     → must PASS
    ├─→ npm test              → must PASS
    ├─→ npm run build         → must PASS
    ├─→ CodeRabbit review     → 0 CRITICAL issues
    ├─→ Story status          → "Done" or "Ready for Review"
    ├─→ No uncommitted changes
    └─→ No merge conflicts
    │
    ▼ (all pass)
@devops presents quality gate summary
    │
    ▼
User confirms
    │
    ▼
@devops executes git push (exclusive authority)
    │
    ▼
@devops creates PR with generated description
```

### CodeRabbit Self-Healing Loop

```
iteration = 0

WHILE iteration < max_iterations:       # @dev: 2, @qa: 3
  1. Run CodeRabbit review
  2. Parse output by severity

  IF no CRITICAL issues (@dev) / no CRITICAL+HIGH (@qa):
    → Log "Passed"
    → BREAK

  IF issues found:
    → Attempt auto-fix
    → iteration++
    → CONTINUE

IF max iterations reached AND issues remain:
  → Log "Failed"
  → HALT, require human intervention
  → DO NOT mark story complete
```

---

## External Tools & MCP Governance

### MCP Server Configuration

**Project-level:** `.mcp.json` (created by `mcp-installer.js`)
**Global:** `~/.aios/mcp/global-config.json`

### Docker MCP Toolkit Presets

From `.aios-core/core-config.yaml`:

| Preset | Servers | Requirements |
|--------|---------|-------------|
| **Minimal** | context7, desktop-commander, playwright | No API keys needed |
| **Full** | All minimal + exa | Requires `EXA_API_KEY` |

### Authentication Model

| Method | Tools | Notes |
|--------|-------|-------|
| None | browser, context7, desktop-commander | No setup required |
| Environment Variable | exa (`EXA_API_KEY`), n8n (`N8N_API_KEY`), clickup (`CLICKUP_API_TOKEN`) | Must be set before use |
| OAuth 2.0 | supabase, google-workspace | Interactive auth flow via Claude Code |

### MCP Management Authority

Only `@devops` can manage MCP servers:

| Command | Description |
|---------|-------------|
| `*search-mcp` | Search available MCPs in Docker MCP Toolkit catalog |
| `*add-mcp` | Add MCP server to Docker MCP Toolkit |
| `*list-mcps` | List currently enabled MCPs |
| `*remove-mcp` | Remove MCP server |
| `*setup-mcp-docker` | Initial Docker MCP Toolkit configuration |

---

## Related Documents

- [Constitution](.aios-core/constitution.md) — Supreme governance document
- [High-Level Architecture](./high-level-architecture.md) — System architecture overview
- [Agent Responsibility Matrix](./agent-responsibility-matrix.md) — Detailed agent scope
- [Agent Tool Integration Guide](./agent-tool-integration-guide.md) — Tool integration details
- [Module System](./module-system.md) — Module dependency rules

---

*Synkra AIOS Governance Model v1.0.0*
*Constitution-Driven | Agent-Enforced | Tool-Validated*
