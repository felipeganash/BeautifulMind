# Installation acceptance contract

Run each scenario with a fresh temporary Codex home and project fixture. Capture
the resulting files, manifest record, and final bootstrap report.

## RED baseline

| Date | Evidence type | Expected status | Observed status |
| --- | --- | --- | --- |
| 2026-08-05 | Static presence check | Pass after product delivery | **FAIL (exit 1)**: `INSTALL.md` is absent; later checks short-circuit. Runtime is **NO CONFIRMADO**. |

Command (verbatim):

```sh
test -f INSTALL.md && test -f skill/beautiful-mind/SKILL.md && test "$(find agents -name '*.toml' | wc -l | tr -d ' ')" = 7
```

## Cases

### I-01 — Empty project install

Given a writable empty project and no BeautifulMind global installation.
When bootstrap installs the pinned official revision with project scope after choices are supplied.
Then it writes only the allowlisted project artefacts, creates `.codex/beautifulmind/installation.json` with revision and effective hashes, adds one managed activation block, and reports `VALIDACIÓN ESTÁTICA COMPLETA`; `RUNTIME CONFIRMADO` remains absent until a new task exercises it.

### I-02 — Empty global install

Given a writable empty Codex home and no project installation.
When bootstrap installs the pinned official revision with global scope.
Then it writes only global destinations, creates `~/.codex/beautifulmind/installation.json`, and no project artefact is created.

### I-03 — Preserve external instructions byte-for-byte

Given an effective instructions file containing arbitrary bytes before and after no managed block.
When bootstrap adds the BeautifulMind block.
Then the prefix and suffix byte sequences are identical before and after installation; only the explicit managed-marker interval is new.

### I-04 — Override is effective

Given both `AGENTS.md` and `AGENTS.override.md` in the selected scope.
When bootstrap prepares installation.
Then it selects and changes only `AGENTS.override.md`; `AGENTS.md` bytes remain identical.

### I-05 — Other scope duplicate stops before writes

Given BeautifulMind is already installed in the non-selected scope.
When bootstrap selects the other scope.
Then it reports a duplicate-scope conflict and every candidate destination hash remains unchanged.

### I-06 — Foreign collision stops before writes

Given an existing non-BeautifulMind agent or skill uses a destination or name reserved by the manifest.
When bootstrap inventories conflicts.
Then it reports the colliding path and makes no writes or replacement.

### I-07 — Modified owned artefact blocks update

Given an installed artefact whose current hash differs from its recorded installation hash.
When bootstrap attempts an update.
Then it reports a visible conflict, preserves the modified bytes, and does not update the managed block or registration.

### I-08 — Language and rendering choices persist

Given either `es` or `en`, and either `dual` or `technical`, explicitly selected during installation.
When bootstrap completes.
Then the selected values appear inside the managed block and the final report uses the selected language and profile; all four combinations are accepted.

### I-09 — Maximum preset needs explicit authorization

Given maximum preset was not explicitly authorized.
When bootstrap evaluates optional capabilities.
Then it does not add or alter model/reasoning configuration. Given explicit authorization and an available compatible model, it may add only the documented maximum configuration; an existing collision remains a conflict.

### I-10 — Status labels separate static and runtime evidence

Given static artefact validation passes but no new task has used the installed process.
When bootstrap reports completion.
Then it reports `VALIDACIÓN ESTÁTICA COMPLETA` and `RUNTIME` as `NO CONFIRMADO`, never `RUNTIME CONFIRMADO`.
