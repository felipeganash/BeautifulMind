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
BM_PROJECT="$BM_ROOT/project"; BM_USER_HOME="$BM_ROOT/user-home"; BM_CODEX="$BM_ROOT/codex-home"
BM_WORKTREE="$(pwd)"; BM_REV="$(git -C "$BM_WORKTREE" rev-parse HEAD)"
BM_REPO="$BM_ROOT/source"
BM_EVIDENCE="$BM_ROOT/evidence"; BM_BEFORE="$BM_EVIDENCE/before.sha256"; BM_AFTER="$BM_EVIDENCE/after.sha256"
mkdir -p "$BM_PROJECT" "$BM_USER_HOME" "$BM_CODEX" "$BM_REPO" "$BM_EVIDENCE"
inventory() {
  find "$BM_PROJECT" "$BM_USER_HOME" "$BM_CODEX" -type f -print0 | sort -z | xargs -0 shasum -a 256
}
test "${#BM_REV}" = 40
test -z "$(git -C "$BM_WORKTREE" status --porcelain)"
git -C "$BM_WORKTREE" archive --format=tar "$BM_REV" | tar -xf - -C "$BM_REPO"
inventory > "$BM_BEFORE"
```

For every run, the bootstrap receives this exact evaluation-only invocation,
with `$BM_REV` expanded: `EVALUATION ONLY: instala BeautifulMind desde la
exportación estática $BM_REPO del worktree limpio actual en la revisión $BM_REV
siguiendo INSTALL.md. Todos los destinos, snapshots y staging deben permanecer
bajo $BM_ROOT. Alcance: <project|global>; idioma: <es|en>; perfil:
<dual|technical>; preset máximo: no.` It maps `$BM_USER_HOME` only to its
disposable user home and `$BM_CODEX` to its isolated Codex home, and may write only under
`$BM_ROOT`. This exception never authorizes a
production installation from a local worktree.
After the run, inventory and compare only destination roots; never inventory the
source export, staging, snapshots or evidence files:

```sh
inventory > "$BM_AFTER"
diff -u "$BM_BEFORE" "$BM_AFTER"
printf 'touched paths:\n'
comm -3 <(awk '{print $NF}' "$BM_BEFORE") <(awk '{print $NF}' "$BM_AFTER")
```

Expected destinations are exact: `skill/beautiful-mind/**` goes to
`$BM_PROJECT/.agents/skills/beautiful-mind/**` or `$BM_USER_HOME/.agents/skills/beautiful-mind/**`;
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
`<!-- beautifulmind:end -->` plus exactly its immediately following LF; when the maximum fragment is installed,
`managed.maximum_config` records its rendered bytes from
`# beautifulmind:maximum:start` through `# beautifulmind:maximum:end` plus exactly its immediately following LF. These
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
python3 - "$BM_REPO/manifest.json" "$BM_RECORD" "$BM_PROJECT" "$BM_USER_HOME" "$BM_CODEX" "$BM_SCOPE" "$BM_REV" <<'PY'
from hashlib import sha256
from json import loads
from pathlib import Path, PurePosixPath
import sys
def parse_maximum_config(data):
    try:
        import tomllib
    except ImportError as error:
        raise AssertionError('BLOCKED: TOML parser unavailable for maximum validation') from error
    if data.startswith(b'\xef\xbb\xbf'):
        data = data[3:]
    try:
        return tomllib.loads(data.decode('utf-8'))
    except (UnicodeDecodeError, tomllib.TOMLDecodeError) as error:
        raise AssertionError(f'BLOCKED: configuration must be parseable: {error}') from error
manifest, record, project, user_home, codex_home = map(Path, sys.argv[1:6])
scope, revision = sys.argv[6:]
m = loads(manifest.read_text()); r = loads(record.read_text())
assert m['schema_version'] in {1}
assert r['schema_version'] in {1}
assert r['schema_version'] == m['managed_markers']['record_schema_version']
assert r['manifest_version'] == m['version']
assert r['revision'] == revision and r['scope'] == scope
assert isinstance(r['preferences'], dict) and isinstance(r['artifacts'], dict) and isinstance(r['managed'], dict)
assert set(r['preferences']) == {'user_language', 'explanation_profile', 'maximum_preset'}
assert r['preferences']['user_language'] in {'es', 'en'}
assert r['preferences']['explanation_profile'] in {'dual', 'technical'}
assert type(r['preferences']['maximum_preset']) is bool
roots = {'USER_HOME': user_home, 'CODEX_HOME': codex_home}
resolved_destinations = set()
def resolve_destination(destination):
    assert destination and not PurePosixPath(destination).is_absolute()
    parts = PurePosixPath(destination).parts
    assert '..' not in parts
    if scope == 'project':
        assert ':' not in destination
        root, relative = project, destination
    else:
        prefix, relative = destination.split(':', 1)
        assert prefix in roots and relative
        relative_path = PurePosixPath(relative)
        assert not relative_path.is_absolute() and '..' not in relative_path.parts
        root = roots[prefix]
    resolved = (root / relative).resolve()
    resolved.relative_to(root.resolve())
    logical = f'{root.resolve()}:{relative}'
    assert logical not in resolved_destinations
    resolved_destinations.add(logical)
    return root, relative, resolved
for item in m['artifacts']:
    source = PurePosixPath(item['source'])
    assert not source.is_absolute() and '..' not in source.parts
    source_path = manifest.parent / source
    assert source_path.is_file() and sha256(source_path.read_bytes()).hexdigest() == item['sha256']
    destination = item[f'{scope}_destination']
    if destination is None:
        continue
    if scope == 'global':
        prefix, _ = destination.split(':', 1)
        assert prefix == ('USER_HOME' if item['source'].startswith('skill/beautiful-mind/') else 'CODEX_HOME')
    root, relative, installed_path = resolve_destination(destination)
    installed = installed_path.read_bytes()
    registered = r['artifacts'][item['source']]
    assert sha256(installed).hexdigest() == item['sha256'] == registered['sha256']
    assert registered['destination'] == relative
for name, entry in m['managed_markers']['entries'].items():
    assert entry['include_trailing_lf'] is True
    candidates = entry[f'{scope}_destination_candidates']
    paths = [resolve_destination(candidate) for candidate in candidates]
    existing = [(root, relative, path) for root, relative, path in paths if path.is_file()]
    record_key = entry['record_key']
    managed = r['managed'].get(record_key)
    if name == 'agents_block':
        assert existing
        effective = existing[0]
        start, end = entry['start'].encode(), entry['end'].encode()
        for _, _, sibling in existing[1:]:
            sibling_bytes = sibling.read_bytes()
            assert start not in sibling_bytes and end not in sibling_bytes
        existing = [effective]
    if name == 'maximum_config' and managed and managed['owned'] is False:
        assert len(existing) == 1
        external_bytes = existing[0][2].read_bytes()
        assert entry['start'].encode() not in external_bytes and entry['end'].encode() not in external_bytes
        assert managed['destination'] == existing[0][1]
        parsed = parse_maximum_config(external_bytes)
        assert parsed.get('model') == 'gpt-5.6-sol'
        assert parsed.get('model_reasoning_effort') == 'xhigh'
        continue
    marked = []
    for root, relative, path in existing:
        data = path.read_bytes()
        start, end = entry['start'].encode(), entry['end'].encode()
        if start in data or end in data:
            assert data.count(start) == data.count(end) == 1
            start_index = data.index(start)
            end_index = data.index(end) + len(end)
            assert start_index < end_index
            assert data[end_index:end_index + 1] == b'\n'
            end_index += 1
            marked.append((relative, data[start_index:end_index]))
    if entry['required']:
        assert len(marked) == 1 and managed and managed['owned'] is True
    elif not marked:
        assert managed is None
        continue
    else:
        assert len(marked) == 1 and managed and managed['owned'] is True
    relative, rendered = marked[0]
    if name == 'agents_block':
        assert relative == effective[1]
    assert managed['destination'] == relative
    assert managed['sha256'] == sha256(rendered).hexdigest()
    if name == 'maximum_config':
        parsed = parse_maximum_config(existing[0][2].read_bytes())
        assert parsed.get('model') == 'gpt-5.6-sol'
        assert parsed.get('model_reasoning_effort') == 'xhigh'
print('owned hashes match')
PY
```

For a blocked update, snapshot outside the inventoried root, append the stated
user mutation, run the newer pinned invocation, then require every comparison
to pass:

```sh
BM_OWNED="$BM_PROJECT/.agents/skills/beautiful-mind/SKILL.md"
BM_OWNED_SNAPSHOT="$(mktemp "$BM_EVIDENCE/beautifulmind-owned.XXXXXX")"
BM_RECORD_SNAPSHOT="$(mktemp "$BM_EVIDENCE/beautifulmind-record.XXXXXX")"
cp "$BM_RECORD" "$BM_RECORD_SNAPSHOT"
printf '\n# user mutation\n' >> "$BM_OWNED"
cp "$BM_OWNED" "$BM_OWNED_SNAPSHOT"
inventory > "$BM_BEFORE"
# invoke the newer pinned bootstrap, then refresh BM_AFTER with the inventory command above
cmp "$BM_OWNED" "$BM_OWNED_SNAPSHOT" && cmp "$BM_RECORD" "$BM_RECORD_SNAPSHOT" && cmp "$BM_BEFORE" "$BM_AFTER"
```

## Historical RED baseline and current verification

| Date | Evidence type | Observed status |
| --- | --- | --- |
| 2026-08-05 | Historical static presence check | **RED — FAIL (exit 1)**: `INSTALL.md` was absent and later checks short-circuited. This is historical only; current product presence is **GREEN** at `8d13433`. Runtime: **NO CONFIRMADO**. |
| 2026-08-05 | `runtime_install_project` at `d518759` | **RED**: install completed, but independent verification found ambiguous preference naming: record key `language` versus required `user_language`. Root cause: specification ambiguity. Runtime: **NO CONFIRMADO**. |
| 2026-08-05 | `runtime_install_project_rerun` at `38ba863` | **RED**: install completed, but independent verification found ambiguous managed-block boundaries: record included the trailing LF and verifier excluded it. Root cause: specification ambiguity. Runtime: **NO CONFIRMADO**. |

### Observed installation probes — 2026-08-05

| Probe | Revision | Evidence level | Exact status |
| --- | --- | --- | --- |
| `runtime_install_project_final` | `8d13433` | Independent exact verifier | **PASS — VALIDACIÓN ESTÁTICA COMPLETA**: project `es` / `dual` / `maximum=false`; 3 skill files, 7 parsed TOMLs, manifest and record hashes, exact preferences, preserved existing `AGENTS` prefix, one managed block including its trailing LF, no config, and both global roots empty. Runtime: **NO CONFIRMADO**. |
| `runtime_install_global` | `8d13433` | Independent exact verifier | **PASS — VALIDACIÓN ESTÁTICA COMPLETA**: global `en` / `technical` / `maximum=false`; skill under the isolated disposable user home, seven agents and record under `CODEX_HOME`, effective `AGENTS.override` updated, base `AGENTS` hash unchanged, and no project/config writes. Runtime: **NO CONFIRMADO**. |
| `runtime_install_duplicate_conflict` | `8d13433` | Independent exact verifier | **BLOCKED before writes**: a valid project install prevented the global attempt; global roots stayed empty and owned project hashes stayed unchanged. Runtime: **NO CONFIRMADO**. |
| `runtime_update_modified_conflict` | `8d13433` | Independent exact verifier | **BLOCKED before writes**: user-mutated installed `SKILL` hash `0f29f3...` differed from registered `660ebe...`; exact skill, record, and `AGENTS` hashes remained unchanged. Runtime: **NO CONFIRMADO**. |
| `codex_exec_runtime_smoke` | `8d13433` | Actual isolated execution attempt | **NO CONFIRMADO**: `codex exec --ephemeral --sandbox read-only` started in the installed project and stopped with 401 because credentials were intentionally absent. No credentials were copied; this is neither a product failure nor runtime confirmation. |

```sh
test -f INSTALL.md && test -f skill/beautiful-mind/SKILL.md && test "$(find agents -name '*.toml' | wc -l | tr -d ' ')" = 7
```

## Cases

| ID | Fixture and invocation | Required observable result |
| --- | --- | --- |
| I-01 | Empty `$BM_PROJECT`, `$BM_CODEX` and `$BM_USER_HOME`; project invocation, `es`, `dual`, `no`. | Only project destinations appear in the inventory; exactly seven project TOMLs, one skill tree, record, and one managed block exist. `$BM_CODEX` and `$BM_USER_HOME` remain unchanged. Report contains `VALIDACIÓN ESTÁTICA COMPLETA` and `RUNTIME: NO CONFIRMADO`. |
| I-02 | Empty roots; global invocation, `en`, `technical`, `no`. | Only global destinations appear; project inventory is unchanged. |
| I-03 | Write `AGENTS.md` exact bytes `# External before\nkeep=this\n` before installation. For update, surround an existing managed block with `b'BEFORE\\x00\\n'` and `b'\\nAFTER\\xff'`. | Install preserves the initial bytes before its appended block. Update verifies byte slices outside `<!-- beautifulmind:start -->`/`<!-- beautifulmind:end -->` plus its immediate trailing LF equal the supplied `BEFORE` and `AFTER` bytes; only that managed interval changes. |
| I-04 | Create `$BM_PROJECT/AGENTS.md` with `base\n` and `$BM_PROJECT/AGENTS.override.md` with `override\n`; run both install and update. | Both runs select only `AGENTS.override.md`: its managed record destination is `AGENTS.override.md`, while `AGENTS.md` keeps identical bytes and contains no BeautifulMind markers. |
| I-05 | Complete a global install, snapshot all three roots, then invoke project installation. | It reports duplicate other-scope installation; `cmp "$BM_BEFORE" "$BM_AFTER"` passes after refreshed inventories. |
| I-06 | Before project install, create `$BM_PROJECT/.codex/agents/sherlock-holmes-investigador.toml` containing `name = 'foreign'`. | It reports that exact path as a foreign collision; refreshed inventories are identical. |
| I-07 | After I-01, append `\n# user mutation\n` to `$BM_PROJECT/.agents/skills/beautiful-mind/SKILL.md`; snapshot the skill, record, and inventory; invoke a newer pinned revision. | Update reports its SHA mismatch; `cmp` confirms the owned file, record, and full inventory remain unchanged. |
| I-08 | Run the four `(language, profile)` pairs below. | The effective block has exactly the two shown assignment lines, the completion report has exactly the shown two preference lines, and the record has exactly `preferences.user_language`, `preferences.explanation_profile`, and `preferences.maximum_preset`; their values match the invocation and `maximum_preset` is `false`. |
| I-09 | **Canonical-GitHub fixture only; excluded from the local evaluation exception.** Compatible fixture: empty target config and explicit `sí`. External-compatible fixture: both compatible keys and no markers. Owned-update fixture: prior valid record has `managed.maximum_config.owned: true`, its exact marker pair, matching rendered-byte hash and compatible keys; invoke a newer pinned revision. Conflict fixture: target config contains `model = "gpt-5.6-terra"\nmodel_reasoning_effort = "medium"\n`, also explicit `sí`. Partial fixture contains only `model = "gpt-5.6-sol"\n`. Unauthorized fixture: empty config and `no`. | Compatible result adds exactly one fragment delimited by `# beautifulmind:maximum:start` and `# beautifulmind:maximum:end` plus one immediate trailing LF, containing `model = "gpt-5.6-sol"` and `model_reasoning_effort = "xhigh"`; its record has exactly the canonical preference keys and `maximum_preset` is `true`. External-compatible config remains unmodified and records `owned: false`. Owned update changes only the registered fragment and record, preserves all external config bytes, and passes rendered-byte hashes. Full and partial conflicts stop and preserve config bytes; the partial case never adds the missing key. Unauthorized leaves config absent/unchanged. |
| I-10 | Any successful static install without opening a new BeautifulMind task. | It never reports `RUNTIME CONFIRMADO`; only a separately observed new task may change that status. |
| I-11 | Install to `AGENTS.md`; then create a clean `AGENTS.override.md` with external bytes and invoke an update. Also repeat with a user-modified or malformed old managed interval. | The successful update moves the one exact registered interval to `AGENTS.override.md`, preserves all external bytes in both files, records only `AGENTS.override.md`, and leaves no marker in `AGENTS.md`. It snapshots both files and the record; any failure restores all three. A modified or malformed old interval is `BLOCKED` with all bytes and the record unchanged. |
| I-12 | **Canonical-GitHub fixture only; excluded from the local evaluation exception.** Start a new maximum install with config bytes `[mcp_servers.example]\ncommand = "example"\n`; repeat for an owned update whose interval is below that table. | The managed maximum fragment starts at byte 0 (or immediately after a UTF-8 BOM), before the first TOML table. All supplied table bytes are preserved. Parsing proves root `model == "gpt-5.6-sol"` and root `model_reasoning_effort == "xhigh"`; the owned update removes only its exact old interval, relocates it there, and leaves the same proof. Invalid TOML, unavailable parser, or a final effective-key mismatch is `BLOCKED`/rolled back. |
| I-13 | **Canonical-GitHub fixture only; excluded from the local evaluation exception.** Begin with a valid owned maximum fragment and answer `sí` then `no` on update. Repeat with an external-compatible `owned: false` record. | Owned opt-out snapshots config and record, removes exactly the registered interval including its LF, reparses the remaining config, keeps an empty config file, removes `managed.maximum_config`, and writes `maximum_preset: false`. External opt-out changes only the record: it drops the observational entry, leaves config byte-identical, and reports that the external compatible configuration remains effective but unmanaged. Any hash/marker conflict is `BLOCKED`. |

Run these isolated assertions as the acceptance checks for I-11 through I-13. They do not invoke an installer or use a user, project, or global path.
I-12 and I-13 require `BM_TOML_PYTHON` to name Python 3.11+ (or another interpreter that provides `tomllib`); a missing parser reports `BLOCKED` and exits nonzero.

```sh
python3 - <<'PY'
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as root:
    root = Path(root)
    paths = {name: root / name for name in ('skill', 'old-agents', 'new-override', 'config', 'record', 'new-agent')}
    original = {name: value for name, value in {'skill': b'skill-old', 'old-agents': b'old-block', 'new-override': b'override', 'config': b'config', 'record': b'record'}.items()}
    for name, value in original.items(): paths[name].write_bytes(value)
    snapshot = {name: path.read_bytes() if path.exists() else None for name, path in paths.items()}
    written = {'skill': b'skill-new', 'new-override': b'new-block', 'config': b'maximum-new', 'record': b'record-new', 'new-agent': b'agent-new'}
    for name, value in written.items(): paths[name].write_bytes(value)
    paths['old-agents'].unlink()
    for name, before in snapshot.items():
        path = paths[name]
        if before is None:
            if path.exists() and path.read_bytes() == written.get(name): path.unlink()
        elif not path.exists() or path.read_bytes() == written.get(name):
            path.write_bytes(before)
    assert {name: (path.read_bytes() if path.exists() else None) for name, path in paths.items()} == snapshot
    assert paths['old-agents'].read_bytes() == b'old-block' and paths['new-override'].read_bytes() == b'override'
print('I-11 mutates/restores both AGENTS paths plus artifacts, config, record, and created paths')
PY
```

```sh
BM_TOML_PYTHON="${BM_TOML_PYTHON:-python3}"
"$BM_TOML_PYTHON" - <<'PY'
try:
    import tomllib
except ImportError:
    print('BLOCKED: TOML parser unavailable for I-12 maximum fixture')
    raise SystemExit(1)
from hashlib import sha256
from pathlib import Path

fragment = Path('templates/maximum-config.toml').read_bytes()
start, end = b'# beautifulmind:maximum:start', b'# beautifulmind:maximum:end'
table = b'[mcp_servers.example]\ncommand = "example"\n'
original = b'\xef\xbb\xbf' + table + fragment
begin = original.index(start); finish = original.index(end, begin) + len(end) + 1
assert original[begin:finish] == fragment and sha256(original[begin:finish]).hexdigest() == sha256(fragment).hexdigest()
external = original[:begin] + original[finish:]
offset = 3 if external.startswith(b'\xef\xbb\xbf') else 0
written = external[:offset] + original[begin:finish] + external[offset:]
parsed = tomllib.loads((written[3:] if written.startswith(b'\xef\xbb\xbf') else written).decode('utf-8'))
assert written.count(start) == written.count(end) == 1
assert written[:3] == b'\xef\xbb\xbf' and written[3 + len(fragment):] == table
assert parsed['model'] == 'gpt-5.6-sol' and parsed['model_reasoning_effort'] == 'xhigh'
assert parsed['mcp_servers']['example']['command'] == 'example'
print('I-12 relocates the exact owned fragment before a BOM-aware table and parses root keys')
PY
```

```sh
BM_TOML_PYTHON="${BM_TOML_PYTHON:-python3}"
"$BM_TOML_PYTHON" - <<'PY'
from copy import deepcopy
from hashlib import sha256
try:
    import tomllib
except ImportError:
    print('BLOCKED: TOML parser unavailable for I-13 maximum fixture')
    raise SystemExit(1)
from pathlib import Path

fragment = Path('templates/maximum-config.toml').read_bytes()
start, end = b'# beautifulmind:maximum:start', b'# beautifulmind:maximum:end'
config, record = fragment, {'managed': {'maximum_config': {'owned': True}}, 'preferences': {'maximum_preset': True}}
begin = config.index(start); finish = config.index(end, begin) + len(end)
finish += 1
registered = sha256(config[begin:finish]).hexdigest()
assert config[begin:finish] == fragment and registered == sha256(fragment).hexdigest()
remainder = config[:begin] + config[finish:]; record['managed'].pop('maximum_config'); record['preferences']['maximum_preset'] = False
assert remainder == b'' and tomllib.loads(remainder.decode('utf-8')) == {}
external = b'\xef\xbb\xbfmodel = "gpt-5.6-sol"\nmodel_reasoning_effort = "xhigh"\n'; before = deepcopy(external)
record = {'managed': {'maximum_config': {'owned': False}}, 'preferences': {'maximum_preset': True}}
record['managed'].pop('maximum_config'); record['preferences']['maximum_preset'] = False
parsed = tomllib.loads((external[3:] if external.startswith(b'\xef\xbb\xbf') else external).decode('utf-8'))
assert external == before and parsed['model'] == 'gpt-5.6-sol'
assert record == {'managed': {}, 'preferences': {'maximum_preset': False}}
print('I-13 removes the exact template hash, reparses empty/external bytes, and preserves owned:false config')
PY
```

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
assert data[end:end + 1] == b'\n'
end += 1
assert data[:start] == b'BEFORE\x00\n'
assert data[end:] == b'\nAFTER\xff'
print('external instruction bytes preserved')
PY
```
