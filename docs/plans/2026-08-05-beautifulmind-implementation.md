# BeautifulMind V1 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Publish a portable, conversation-installed Codex skill in which Sócrates orchestrates seven specialized agents globally or per project without depending on BeeLum.

**Architecture:** The repository contains only declarative Markdown, TOML, JSON and license files. `INSTALL.md` is a bootstrap protocol that another Codex follows from a pinned Git revision; it stages and validates the allowlisted payload, merges a managed activation block without deleting existing rules, records hashes and requires a fresh task for runtime verification.

**Tech Stack:** Codex skills (`SKILL.md`), Codex custom-agent TOML, `AGENTS.md`, JSON manifest, Markdown evaluations, SHA-256, GitHub, MIT license.

---

### Task 1: Define the executable acceptance contract

**Files:**
- Create: `evaluations/installation.md`
- Create: `evaluations/routing.md`
- Reference: `docs/plans/2026-08-05-beautifulmind-design.md`

**Step 1: Write the failing installation scenarios**

Create `evaluations/installation.md` with Given/When/Then cases for:

- Empty project installation.
- Empty global installation.
- Existing unrelated `AGENTS.md` content remains byte-for-byte unchanged outside the managed block.
- Existing `AGENTS.override.md` is selected instead of `AGENTS.md` at the same level.
- Duplicate installation in the other scope stops before writes.
- Foreign colliding agent TOML stops before writes.
- Modified BeautifulMind-owned file stops an update instead of overwriting.
- Spanish/English and dual/technical preferences render correctly.
- Maximum preset requires explicit authorization.
- Static validation and runtime confirmation are reported separately.

**Step 2: Write the failing routing scenarios**

Create `evaluations/routing.md` with prompts and observable pass criteria for:

- Trivial request stays with Sócrates.
- Unknown architecture routes to Sherlock.
- Runtime/UI observation routes to Tim.
- Data/Supabase evidence routes to Donald without mutation.
- Versioned documentation routes to Errol.
- Visual work routes to Leonardo, who avoids gratuitous boxes and remains read-only.
- Non-trivial proposal routes through evidence → Karl → approval → Alan.
- Autoreview findings return to the applicable specialist.
- Missing optional tooling yields a safe fallback or `NEEDS_EVIDENCE`.
- Agent-to-agent communication returns only through Sócrates.

**Step 3: Verify the product does not yet satisfy the contract**

Run:

```bash
test -f INSTALL.md && test -f skill/beautiful-mind/SKILL.md && test "$(find agents -name '*.toml' | wc -l | tr -d ' ')" = 7
```

Expected: FAIL because the product files do not exist yet.

**Step 4: Commit the red contract**

```bash
git add evaluations/installation.md evaluations/routing.md
git commit -m "test: define BeautifulMind acceptance scenarios"
```

### Task 2: Document identities and optional capabilities

**Files:**
- Create: `skill/beautiful-mind/references/agents.md`
- Create: `skill/beautiful-mind/references/capabilities.md`
- Reference: `docs/plans/2026-08-05-beautifulmind-design.md`

**Step 1: Add the agent identity reference**

For Sócrates and each specialist, document exactly:

- Name origin and why it maps to the role.
- Responsibility and activation signals.
- Read/write boundary.
- Required evidence and return contract.
- Behavior when a capability is unavailable.

Preserve these role titles: Sócrates — Orchestrator; Sherlock Holmes — Investigator; Alan Mathison Turing — Implementer; Tim Berners-Lee — Navigator; Donald D. Chamberlin — Data and Supabase; Errol Morris — Documentation; Leonardo da Vinci — Integral Designer; Karl Popper — Critic.

**Step 2: Add the capability catalog**

Document Codex as the only requirement. Map optional capabilities to owners and classify them using only `AVAILABLE`, `MISSING` or `NO CONFIRMADO`. Include Autoreview, Superpowers, Codebase Memory MCP, `rg`, Git, terminal/testing, browser/Chrome, Supabase, official docs/OpenAI Docs, Design Foundations, Frontend Design, Product Design, Creative Production, ImageGen, Figma, Canva and Ponytail Review. State that BeautifulMind diagnoses but never installs them automatically.

**Step 3: Check portability language**

Run:

```bash
rg -n "BeeLum|ganash/Documents|project_ref|supabase_beelum|cloudflare_beelum" skill/beautiful-mind/references
```

Expected: no matches.

**Step 4: Commit**

```bash
git add skill/beautiful-mind/references
git commit -m "docs: define BeautifulMind roles and capabilities"
```

### Task 3: Create the seven Codex agent profiles

**Files:**
- Create: `agents/sherlock-holmes-investigador.toml`
- Create: `agents/alan-mathison-turing-implementador.toml`
- Create: `agents/tim-berners-lee-navegador.toml`
- Create: `agents/donald-chamberlin-supabase.toml`
- Create: `agents/errol-morris-documentacion.toml`
- Create: `agents/leonardo-da-vinci-disenador.toml`
- Create: `agents/karl-popper-critico.toml`
- Reference source: `/Users/ganash/Documents/codigos-proyectos/BeeLum/BeeLum-Tiktok-Live-Conector/.codex/agents/*.toml`

**Step 1: Author read-only profiles**

Create Sherlock, Tim, Donald, Errol, Leonardo and Karl with the required keys `name`, `description` and `developer_instructions`. Their instructions must:

- Remove every BeeLum path, product rule and fixed MCP name.
- State read-only behavior explicitly.
- Prefer the role's recommended capability when available.
- Fall back to native inspection where safe.
- Return `NEEDS_EVIDENCE` or `BLOCKED` instead of inventing evidence.
- Return only to Sócrates and never delegate to sibling agents.

**Step 2: Author Alan's writer profile**

Alan must be the only specialist permitted to edit workspace files. Require a bounded task, acceptance criteria, ownership, constraints and evidence before writing. Tell Alan not to revert unrelated changes and to return changed files plus verification.

**Step 3: Preserve role-specific critical contracts**

- Donald never mutates a database and never enumerates unrelated schemas.
- Leonardo covers UI/UX, identity, campaigns, multimedia, overlays, OBS and motion; it avoids unnecessary boxes, borders and lines.
- Karl receives a falsifiable brief, seeks disconfirming evidence, checks overengineering and never implements.
- Errol prefers primary and official sources.
- Tim distinguishes observation from inference.
- Sherlock maps cause, ownership, callers/callees and impact before proposing a fix.

**Step 4: Parse and count the profiles**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
import tomllib

files = sorted(Path('agents').glob('*.toml'))
assert len(files) == 7, files
for path in files:
    data = tomllib.loads(path.read_text())
    for key in ('name', 'description', 'developer_instructions'):
        assert data.get(key), (path, key)
print('7 agent profiles valid')
PY
```

Expected: `7 agent profiles valid`.

**Step 5: Commit**

```bash
git add agents
git commit -m "feat: add BeautifulMind specialist agents"
```

### Task 4: Create activation and maximum-preset templates

**Files:**
- Create: `templates/AGENTS.block.md`
- Create: `templates/maximum-config.toml`

**Step 1: Create the managed activation block**

Use stable markers:

```markdown
<!-- beautifulmind:start -->
## BeautifulMind
...
<!-- beautifulmind:end -->
```

The block must contain placeholders `{{USER_LANGUAGE}}` and `{{EXPLANATION_PROFILE}}`, automatic routing for non-trivial work, the sole-hub rule, read-only boundaries, Karl ordering, compact internal communication, safe degradation and the three closed states. It must say that project-specific instructions take precedence when they do not disable safety.

**Step 2: Create the optional maximum fragment**

The fragment contains only the direct settings needed to request `gpt-5.6-sol` and `xhigh`. Add comments stating that it is optional, compatibility must be confirmed and existing conflicting keys must never be overwritten automatically.

**Step 3: Verify placeholders and markers**

Run:

```bash
rg -n "beautifulmind:start|beautifulmind:end|USER_LANGUAGE|EXPLANATION_PROFILE" templates/AGENTS.block.md
rg -n "gpt-5.6-sol|xhigh" templates/maximum-config.toml
```

Expected: all six terms are present.

**Step 4: Commit**

```bash
git add templates
git commit -m "feat: add BeautifulMind activation templates"
```

### Task 5: Write and pressure-test the BeautifulMind skill

**Files:**
- Create: `skill/beautiful-mind/SKILL.md`
- Reference: `skill/beautiful-mind/references/agents.md`
- Reference: `skill/beautiful-mind/references/capabilities.md`
- Reference source: `/Users/ganash/Documents/codigos-proyectos/BeeLum/BeeLum-Tiktok-Live-Conector/.agents/skills/socrates-orquestador/SKILL.md`

**Step 1: Run RED routing probes without the skill**

Using `@superpowers:writing-skills`, give fresh agents at least these prompts without BeautifulMind context and record whether they violate the desired contract in `evaluations/routing.md`:

- A vague voice-transcribed architecture request.
- A proposed repair with insufficient cause evidence.
- A visual redesign likely to produce card-on-card UI.
- An Autoreview finding whose fix ownership is ambiguous.

Expected: at least one baseline response skips clarification, falsification, role boundary or routing. Record observed behavior, not a fabricated failure.

**Step 2: Write minimal skill frontmatter**

Use:

```yaml
---
name: beautiful-mind
description: Use automatically for non-trivial Codex work that benefits from intent reconstruction, evidence-led routing, specialist delegation, falsifiable critique, implementation ownership, or integrated verification.
---
```

**Step 3: Implement Sócrates' orchestration contract**

Adapt only the portable core from the BeeLum skill:

- Evidence hierarchy.
- Intent reconstruction for possible speech-to-text.
- Direct path for trivial work.
- Conditional delegation, one specialist by default and maximum three.
- Sole-hub envelopes and no sibling handoffs.
- Read-only versus writer boundaries.
- `COMPLETE`, `NEEDS_EVIDENCE`, `BLOCKED` and one directed follow-up.
- Eight-field falsifiable Karl brief and verdicts.
- Evidence → Karl → approval → Alan ordering.
- Autoreview findings routed back through Sócrates.
- User language/profile loaded from the installed activation block.

Keep operational instructions in `SKILL.md`; link detailed identity and capability explanations from `references/`.

**Step 4: Validate the skill**

Run:

```bash
/Users/ganash/.codex/bin/validate-skill skill/beautiful-mind
```

Expected: validation passes with no errors.

**Step 5: Run GREEN routing probes**

Give fresh agents the same prompts with the skill available. Expected: each satisfies the criteria recorded in `evaluations/routing.md` without requiring unnecessary agents. Add the observed results.

**Step 6: Commit**

```bash
git add skill/beautiful-mind evaluations/routing.md
git commit -m "feat: add Socrates orchestration skill"
```

### Task 6: Write the conversational bootstrap and public documentation

**Files:**
- Create: `INSTALL.md`
- Create: `README.md`
- Create: `LICENSE`

**Step 1: Write `INSTALL.md` as an imperative Codex protocol**

The guide must:

- Treat the invoking Codex as a temporary bootstrap, not as Sócrates or Alan.
- Verify the canonical repository owner `felipeganash/BeautifulMind` and pin a commit or tag.
- Ask scope, Spanish/English, dual/technical and optional maximum preset.
- Perform a complete read-only preflight before any write.
- Reject global/project duplication and foreign collisions.
- Download only manifest-allowlisted static files and execute no repository script.
- Stage and validate before destinations are changed.
- Preserve unrelated rules exactly and add/update only the marked block.
- Write skill, agents, installation record and activation block in the approved order.
- Roll back from snapshots on a final validation failure when safe.
- Preserve user-modified owned files during updates by stopping on hash mismatch.
- Diagnose optional capabilities without installing them.
- Report static versus runtime status and require a fresh Codex task.

Include exact project/global source-to-destination mappings and concise example installation records.

**Step 2: Write the human-facing README**

Lead with the outcome, the `@FelipeGanash` authorship statement and one copy-ready prompt:

```text
Instala BeautifulMind desde https://github.com/felipeganash/BeautifulMind siguiendo su guía oficial.
```

Explain global versus project scope, the two communication preferences, the eight minds, optional capabilities, update behavior and the requirement to open a new task. Link to `INSTALL.md`, the agent reference, capabilities and evaluations.

**Step 3: Add the MIT license**

Use the standard MIT text with `Copyright (c) 2026 Felipe Ganash`.

**Step 4: Check attribution and install prompt**

Run:

```bash
rg -n "Felipe Ganash|@FelipeGanash|felipeganash/BeautifulMind" README.md INSTALL.md LICENSE
```

Expected: authorship and canonical repository are visible in the appropriate files.

**Step 5: Commit**

```bash
git add README.md INSTALL.md LICENSE
git commit -m "docs: add conversational installation guide"
```

### Task 7: Generate the allowlisted release manifest

**Files:**
- Create: `manifest.json`
- Modify: `INSTALL.md`

**Step 1: Define the manifest schema**

Use top-level fields `schema_version`, `name`, `version`, `author`, `repository`, `artifacts` and `managed_markers`. Each artifact contains `source`, `sha256`, `project_destination` and `global_destination`; use `null` when a template is not copied directly. Do not hash `manifest.json` itself.

**Step 2: Calculate hashes from final payload bytes**

Use Python stdlib only:

```bash
python3 - <<'PY'
from hashlib import sha256
from pathlib import Path

for path in sorted([*Path('agents').glob('*.toml'), *Path('skill/beautiful-mind').rglob('*'), *Path('templates').glob('*')]):
    if path.is_file():
        print(sha256(path.read_bytes()).hexdigest(), path.as_posix())
PY
```

Copy the resulting SHA-256 values exactly into `manifest.json`.

**Step 3: Validate JSON and every hash**

Run a Python stdlib check that loads `manifest.json`, rejects duplicate sources or destinations, recalculates each artifact hash and asserts equality.

Expected: print `manifest valid`.

**Step 4: Reconcile the guide with the schema**

Confirm every field used by `INSTALL.md` exists in the manifest and that rendered templates are recorded using their installed-byte hashes in `installation.json`, not confused with source-template hashes.

**Step 5: Commit**

```bash
git add manifest.json INSTALL.md
git commit -m "feat: add versioned installation manifest"
```

### Task 8: Verify the complete package

**Files:**
- Modify: `evaluations/installation.md`
- Modify: `evaluations/routing.md`

**Step 1: Run all static gates**

Run:

```bash
/Users/ganash/.codex/bin/validate-skill skill/beautiful-mind
python3 - <<'PY'
from pathlib import Path
import json, tomllib

assert len(list(Path('agents').glob('*.toml'))) == 7
for path in Path('agents').glob('*.toml'):
    data = tomllib.loads(path.read_text())
    assert all(data.get(key) for key in ('name', 'description', 'developer_instructions'))
json.loads(Path('manifest.json').read_text())
print('package structure valid')
PY
! rg -n "BeeLum|/Users/ganash|supabase_beelum|cloudflare_beelum|project_ref" README.md INSTALL.md manifest.json skill agents templates
git diff --check
```

Expected: skill valid, `package structure valid`, no forbidden match and no whitespace errors.

**Step 2: Exercise installation scenarios in temporary directories**

Have a fresh Codex follow `INSTALL.md` against disposable project and global-like roots. Cover clean install, existing rules, conflict and update. It may edit only the disposable roots. Compare before/after content and record actual results in `evaluations/installation.md`.

**Step 3: Exercise routing scenarios**

Run the accepted prompts with the installed skill and profiles available to fresh agents. Record actual observations and distinguish contractual/static evidence from runtime confirmation.

**Step 4: Run Autoreview**

Use `@autoreview` with Codex only over the entire V1 diff. Classify every P0/P1 finding; route ambiguous evidence to Sherlock and confirmed edits to Alan. Repeat the smallest applicable gate until no blocking findings remain.

**Step 5: Final verification and commit**

Re-run Step 1 plus manifest hash validation after every correction, then:

```bash
git add evaluations README.md INSTALL.md LICENSE manifest.json skill agents templates
git commit -m "test: verify BeautifulMind v1"
```

If no files changed after verification, do not create an empty commit.

### Task 9: Integrate and publish

**Files:**
- Review: all V1 files

**Step 1: Verify repository state**

Run:

```bash
git status --short
git log --oneline --decorate -10
git remote -v
```

Expected: clean implementation branch and canonical `origin`.

**Step 2: Use the finishing workflow**

Use `@superpowers:finishing-a-development-branch` to merge the approved implementation into local `main`, rerun the complete static gate from Task 8 and remove the implementation worktree/branch.

**Step 3: Publish only after the final gate**

Push `main` to `https://github.com/felipeganash/BeautifulMind.git`. Confirm the GitHub repository exposes `README.md` and `INSTALL.md` at the canonical link.

