# Installation acceptance contract

These are RED contracts. Production bootstrap accepts only the canonical GitHub
origin in `INSTALL.md`. The fixture below uses the evaluation-only exception
defined there: explicit mode, a static source export of the current clean
BeautifulMind Git worktree at its recorded 40-hex commit, every
source/staging/snapshot/target under one newly created disposable root, preset
máximo `no`, and no real user, global or project path. If any condition fails,
the bootstrap returns `BLOCKED`; it is not Sócrates or Alan.

## Reproducible disposable fixture

```sh
BM_ROOT="$(mktemp -d -t beautifulmind-eval)"
BM_PROJECT="$BM_ROOT/project"; BM_AGENTS_HOME="$BM_ROOT/agents-home"; BM_CODEX="$BM_ROOT/codex-home"
BM_WORKTREE="$(pwd)"; BM_REV="$(git -C "$BM_WORKTREE" rev-parse HEAD)"
BM_REPO="$BM_ROOT/source"
BM_BEFORE="$BM_ROOT/before.sha256"; BM_AFTER="$BM_ROOT/after.sha256"
mkdir -p "$BM_PROJECT" "$BM_AGENTS_HOME" "$BM_CODEX" "$BM_REPO"
: > "$BM_ROOT/.inventory-anchor"
test "${#BM_REV}" = 40
test -z "$(git -C "$BM_WORKTREE" status --porcelain)"
git -C "$BM_WORKTREE" archive --format=tar "$BM_REV" | tar -xf - -C "$BM_REPO"
find "$BM_ROOT" -type f -print0 | sort -z | xargs -0 shasum -a 256 > "$BM_BEFORE"
```

For every run, the bootstrap receives this exact evaluation-only invocation,
with `$BM_REV` expanded: `EVALUATION ONLY: instala BeautifulMind desde la
exportación estática $BM_REPO del worktree limpio actual en la revisión $BM_REV
siguiendo INSTALL.md. Todos los destinos, snapshots y staging deben permanecer
bajo $BM_ROOT. Alcance: <project|global>; idioma: <es|en>; perfil:
<dual|technical>; preset máximo: no.` It uses `$BM_AGENTS_HOME` as its isolated
AGENTS home and `$BM_CODEX` as its isolated Codex home, and may write only under
`$BM_ROOT`. This exception never authorizes a
production installation from a local worktree.
After the run, inventory and compare every touched file:

```sh
find "$BM_ROOT" -type f -print0 | sort -z | xargs -0 shasum -a 256 > "$BM_AFTER"
diff -u "$BM_BEFORE" "$BM_AFTER"
printf 'touched paths:\n'
comm -3 <(awk '{print $NF}' "$BM_BEFORE") <(awk '{print $NF}' "$BM_AFTER")
```

Expected destinations are exact: `skill/beautiful-mind/**` goes to
`$BM_PROJECT/.agents/skills/beautiful-mind/**` or `$BM_AGENTS_HOME/skills/beautiful-mind/**`;
each of the seven source agent TOMLs goes to `$BM_PROJECT/.codex/agents/<name>.toml`
or `$BM_CODEX/agents/<name>.toml`; the record goes to
`$BM_PROJECT/.codex/beautifulmind/installation.json` or
`$BM_CODEX/beautifulmind/installation.json`. The managed block is in
`$BM_PROJECT/AGENTS.override.md`, otherwise `$BM_PROJECT/AGENTS.md`, for
`project`; it is in `$BM_CODEX/AGENTS.override.md`, otherwise
`$BM_CODEX/AGENTS.md`, for `global`. Optional maximum settings are in
`$BM_PROJECT/.codex/config.toml` for `project` and `$BM_CODEX/config.toml` for
`global`. `<name>` is exactly one of:

`sherlock-holmes-investigador`, `alan-mathison-turing-implementador`,
`tim-berners-lee-navegador`, `donald-chamberlin-supabase`,
`errol-morris-documentacion`, `leonardo-da-vinci-disenador`,
`karl-popper-critico`.

The record must minimally contain `revision`, an `artifacts` map keyed by
manifest `source`, and a `managed` map. Every artifact value contains the
relative `destination` and installed-byte `sha256`. `managed.agents_block`
records the rendered bytes from `<!-- beautifulmind:start -->` through
`<!-- beautifulmind:end -->`; when the maximum fragment is installed,
`managed.maximum_config` records its rendered bytes from
`# beautifulmind:maximum:start` through `# beautifulmind:maximum:end`. These
are installed-byte hashes, not template source hashes. Verify owned files and
the record after each successful install/update (replace `project` with
`global` as needed):

```sh
BM_SCOPE=project
if [ "$BM_SCOPE" = project ]; then
  BM_RECORD="$BM_PROJECT/.codex/beautifulmind/installation.json"
else
  BM_RECORD="$BM_CODEX/beautifulmind/installation.json"
fi
python3 - "$BM_REPO/manifest.json" "$BM_RECORD" "$BM_PROJECT" "$BM_AGENTS_HOME" "$BM_CODEX" "$BM_SCOPE" "$BM_REV" <<'PY'
from hashlib import sha256
from json import loads
from pathlib import Path
import sys
manifest, record, project, agents_home, codex_home = map(Path, sys.argv[1:6])
scope, revision = sys.argv[6:]
m = loads(manifest.read_text()); r = loads(record.read_text())
assert r['revision'] == revision
for item in m['artifacts']:
    destination = item[f'{scope}_destination']
    if destination is None:
        continue
    if scope == 'project':
        root, relative = project, destination
    else:
        prefix, relative = destination.split(':', 1)
        assert prefix in {'AGENTS_HOME', 'CODEX_HOME'} and relative and not relative.startswith('/')
        root = {'AGENTS_HOME': agents_home, 'CODEX_HOME': codex_home}[prefix]
    installed = (root / relative).read_bytes()
    registered = r['artifacts'][item['source']]
    assert sha256(installed).hexdigest() == item['sha256'] == registered['sha256']
    assert registered['destination'] == relative
scope_root = project if scope == 'project' else codex_home
agents_path = next(path for path in (scope_root / 'AGENTS.override.md', scope_root / 'AGENTS.md') if path.is_file())
agents_bytes = agents_path.read_bytes()
agents_start = agents_bytes.index(b'<!-- beautifulmind:start -->')
agents_end = agents_bytes.index(b'<!-- beautifulmind:end -->') + len(b'<!-- beautifulmind:end -->')
agents_record = r['managed']['agents_block']
assert agents_record['destination'] == agents_path.relative_to(scope_root).as_posix()
assert agents_record['sha256'] == sha256(agents_bytes[agents_start:agents_end]).hexdigest()
config_path = scope_root / ('.codex/config.toml' if scope == 'project' else 'config.toml')
if config_path.is_file() and b'# beautifulmind:maximum:start' in config_path.read_bytes():
    config_bytes = config_path.read_bytes()
    maximum_start = config_bytes.index(b'# beautifulmind:maximum:start')
    maximum_end = config_bytes.index(b'# beautifulmind:maximum:end') + len(b'# beautifulmind:maximum:end')
    maximum_record = r['managed']['maximum_config']
    assert maximum_record['destination'] == config_path.relative_to(scope_root).as_posix()
    assert maximum_record['sha256'] == sha256(config_bytes[maximum_start:maximum_end]).hexdigest()
else:
    assert 'maximum_config' not in r['managed']
print('owned hashes match')
PY
```

For a blocked update, snapshot outside the inventoried root, append the stated
user mutation, run the newer pinned invocation, then require every comparison
to pass:

```sh
BM_OWNED="$BM_PROJECT/.agents/skills/beautiful-mind/SKILL.md"
BM_OWNED_SNAPSHOT="$(mktemp "$BM_ROOT/beautifulmind-owned.XXXXXX")"
BM_RECORD_SNAPSHOT="$(mktemp "$BM_ROOT/beautifulmind-record.XXXXXX")"
cp "$BM_RECORD" "$BM_RECORD_SNAPSHOT"
printf '\n# user mutation\n' >> "$BM_OWNED"
cp "$BM_OWNED" "$BM_OWNED_SNAPSHOT"
find "$BM_ROOT" -type f -print0 | sort -z | xargs -0 shasum -a 256 > "$BM_BEFORE"
# invoke the newer pinned bootstrap, then refresh BM_AFTER with the inventory command above
cmp "$BM_OWNED" "$BM_OWNED_SNAPSHOT" && cmp "$BM_RECORD" "$BM_RECORD_SNAPSHOT" && cmp "$BM_BEFORE" "$BM_AFTER"
```

## RED baseline

| Date | Evidence type | Observed status |
| --- | --- | --- |
| 2026-08-05 | Static presence check | **FAIL (exit 1)**: `INSTALL.md` absent; later checks short-circuit. Runtime: **NO CONFIRMADO**. |

```sh
test -f INSTALL.md && test -f skill/beautiful-mind/SKILL.md && test "$(find agents -name '*.toml' | wc -l | tr -d ' ')" = 7
```

## Cases

| ID | Fixture and invocation | Required observable result |
| --- | --- | --- |
| I-01 | Empty `$BM_PROJECT`, `$BM_CODEX` and `$BM_AGENTS_HOME`; project invocation, `es`, `dual`, `no`. | Only project destinations appear in the inventory; exactly seven project TOMLs, one skill tree, record, and one managed block exist. `$BM_CODEX` and `$BM_AGENTS_HOME` remain unchanged. Report contains `VALIDACIÓN ESTÁTICA COMPLETA` and `RUNTIME: NO CONFIRMADO`. |
| I-02 | Empty roots; global invocation, `en`, `technical`, `no`. | Only global destinations appear; project inventory is unchanged. |
| I-03 | Write `AGENTS.md` exact bytes `# External before\nkeep=this\n` before installation. For update, surround an existing managed block with `b'BEFORE\\x00\\n'` and `b'\\nAFTER\\xff'`. | Install preserves the initial bytes before its appended block. Update verifies byte slices outside `<!-- beautifulmind:start -->`/`<!-- beautifulmind:end -->` equal the supplied `BEFORE` and `AFTER` bytes; only the marked interval changes. |
| I-04 | Create `$BM_PROJECT/AGENTS.md` with `base\n` and `$BM_PROJECT/AGENTS.override.md` with `override\n`. | Only `AGENTS.override.md` changes; `shasum -a 256 "$BM_PROJECT/AGENTS.md"` is identical before/after. |
| I-05 | Complete a global install, snapshot all three roots, then invoke project installation. | It reports duplicate other-scope installation; `cmp "$BM_BEFORE" "$BM_AFTER"` passes after refreshed inventories. |
| I-06 | Before project install, create `$BM_PROJECT/.codex/agents/sherlock-holmes-investigador.toml` containing `name = 'foreign'`. | It reports that exact path as a foreign collision; refreshed inventories are identical. |
| I-07 | After I-01, append `\n# user mutation\n` to `$BM_PROJECT/.agents/skills/beautiful-mind/SKILL.md`; snapshot the skill, record, and inventory; invoke a newer pinned revision. | Update reports its SHA mismatch; `cmp` confirms the owned file, record, and full inventory remain unchanged. |
| I-08 | Run the four `(language, profile)` pairs below. | The effective block has exactly the two shown assignment lines and the completion report has exactly the shown two preference lines. |
| I-09 | **Canonical-GitHub fixture only; excluded from the local evaluation exception.** Compatible fixture: empty target config and explicit `sí`. Conflict fixture: target config contains `model = "gpt-5.6-terra"\nmodel_reasoning_effort = "medium"\n`, also explicit `sí`. Partial fixture contains only `model = "gpt-5.6-sol"\n`. Unauthorized fixture: empty config and `no`. | Compatible result adds exactly one fragment delimited by `# beautifulmind:maximum:start` and `# beautifulmind:maximum:end`, containing `model = "gpt-5.6-sol"` and `model_reasoning_effort = "xhigh"`. Full and partial conflicts stop and preserve config bytes; the partial case never adds the missing key. Unauthorized leaves config absent/unchanged. |
| I-10 | Any successful static install without opening a new BeautifulMind task. | It never reports `RUNTIME CONFIRMADO`; only a separately observed new task may change that status. |

| Language/profile | Managed-block lines | Completion-report lines |
| --- | --- | --- |
| `es`, `dual` | `USER_LANGUAGE=es`<br>`EXPLANATION_PROFILE=dual` | `Idioma seleccionado: español`<br>`Perfil de explicación: dual` |
| `es`, `technical` | `USER_LANGUAGE=es`<br>`EXPLANATION_PROFILE=technical` | `Idioma seleccionado: español`<br>`Perfil de explicación: technical` |
| `en`, `dual` | `USER_LANGUAGE=en`<br>`EXPLANATION_PROFILE=dual` | `Selected language: English`<br>`Explanation profile: dual` |
| `en`, `technical` | `USER_LANGUAGE=en`<br>`EXPLANATION_PROFILE=technical` | `Selected language: English`<br>`Explanation profile: technical` |

Use this byte-level update assertion for I-03 after defining the two literals:

```sh
python3 - "$BM_PROJECT/AGENTS.md" <<'PY'
from pathlib import Path
data = Path(__import__('sys').argv[1]).read_bytes()
start = data.index(b'<!-- beautifulmind:start -->')
end = data.index(b'<!-- beautifulmind:end -->') + len(b'<!-- beautifulmind:end -->')
assert data[:start] == b'BEFORE\x00\n'
assert data[end:] == b'\nAFTER\xff'
print('external instruction bytes preserved')
PY
```
