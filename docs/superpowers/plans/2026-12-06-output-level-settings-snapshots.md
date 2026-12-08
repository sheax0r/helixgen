# Output-level settings snapshots Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let the owner save the Stadium's output-level settings to a named local file and reapply them (whole or subset, with a preview) to reset levels knocked out of place.

**Architecture:** Two thin CLI verbs under the existing `device settings` group, wrapping the existing `get_property`/`set_property` LAN plumbing — `save` reads the chosen `global.*` keys to a JSON file; `restore` diffs saved-vs-live and writes only differences. A tiny constant names the default output-level key set. Ships in helixgen-core; a companion plugin PR bumps the engine pin, teaches the `device` skill, and syncs `docs/CLI.md`.

**Tech Stack:** Python, click, pytest (`stretchr/testify` is Go-only — N/A here). Device I/O via `helixgen.device.HelixClient`; settings helpers in `helixgen.device.settings`.

**Spec:** `docs/superpowers/specs/2026-12-04-output-level-settings-snapshots-design.md` (in the plugin repo).

## Global Constraints

- Engine behavior lands in **helixgen-core** only; the plugin skill drives the CLI (never patches engine from the plugin repo).
- Reuse existing plumbing: `HelixClient.__enter__` → handle `h` with `h.get_property_def(key)`, `h.get_property(key)` (`.value`), `h.set_property(key, type, value)` → bool, `h.product_info()` (`serial`, `firmware`), `h.sock`; and `settings.py`'s `render_value(d, v)`, `coerce_value(d, raw)`, `all_keys()`, `page_for_key(k)`.
- Default output-level key set, exactly: `global.out.level.qtr`, `global.out.level.xlr`, `global.out.level.spdif`.
- Snapshot files: `$HELIXGEN_SETTINGS_SNAPSHOTS`, else `helixgen_home() / "settings-snapshots"`; one file `<name>.json` per snapshot; `--dir` overrides.
- Verb names: `device settings save` (NOT `snapshot` — `device snapshot`/`device backup` already exist) and `device settings restore`.
- `restore` is per-key resilient: a saved key the firmware doesn't define is skipped with a stderr warning (never a hard fail); a key the device rejects on write is a per-key error that doesn't abort the rest. Mirrors `device backup`'s treatment of firmware-specific keys and `settings list`'s `except (HelixError, ValueError)` per-key pattern.
- `save` is read-only / no lease (like `settings get`); `restore` takes the `globals` lock (like `settings set`).

## Review Focus

- **Empty / nonexistent snapshot name on restore** → clear "no such snapshot `<name>` in `<dir>`" error, not a traceback. (Task 2)
- **`restore` when nothing differs** → reports "already matches, nothing to write," writes nothing, exit 0. (Task 2)
- **`save` with a key the device can't read** (e.g. `--all` hitting a write-only/undefined key) → that key is recorded with an error marker or omitted, the rest still save; `save` never half-writes a corrupt file. (Task 1)
- **`--only` naming a key not in the file** → errors naming the unknown key, writes nothing. (Task 2)
- **Connection lost mid-restore** → stops cleanly and reports which keys were and weren't applied (the `h.sock is None` fast-fail pattern from `settings list`). (Task 2)

---

### Task 1: `device settings save`

**Files:**
- Modify: `src/helixgen/device/settings.py` (add `OUTPUT_LEVEL_KEYS`)
- Modify: `src/helixgen/cli_device.py` (add `_settings_snapshots_root()` + `settings save` command in the `device_settings` group, ~after `device_settings_set`)
- Modify: `tests/test_device_settings_snapshots.py` (new)
- Modify: `tests/test_cli_parity.py` (add the `settings save` contract row)

**Interfaces:**
- Produces: `OUTPUT_LEVEL_KEYS: list[str]` in `settings.py`; file schema on disk:
  `{"serial": str, "firmware": str|None, "captured": iso8601, "keys": {"<key>": {"value": <raw>, "display": str}}}`.
- Consumes: `HelixClient`, `settings.render_value`, `helixgen.home.helixgen_home`.

- [ ] **Step 1: Write the failing tests** in `tests/test_device_settings_snapshots.py`

Use a `FakeClient` (context manager; `get_property_def(k)` returns a namedtuple-like def with `.type/.name/.enum/.vmin/.vmax/.default`, `get_property(k)` returns obj with `.value`, `product_info()` → `{"serial": "SN1", "firmware": "1.4.1"}`, `sock` attr) and `monkeypatch.setattr(helixgen.device, "HelixClient", FakeClient)`, `monkeypatch.setenv("HELIXGEN_HELIX_IP", "10.0.0.99")`, `monkeypatch.setenv("HELIXGEN_SETTINGS_SNAPSHOTS", str(tmp_path))`.

```python
def test_save_default_captures_output_levels(tmp_path, monkeypatch):
    # invoke ["device","settings","save","levels"]; exit 0
    data = json.loads((tmp_path / "levels.json").read_text())
    assert set(data["keys"]) == set(settings.OUTPUT_LEVEL_KEYS)
    assert data["serial"] == "SN1" and "captured" in data
    assert data["keys"]["global.out.level.qtr"]["value"] == <fake qtr value>

def test_save_keys_flag_overrides_default(tmp_path, monkeypatch):
    # ["device","settings","save","x","--keys","global.tuner.type"]
    assert set(json.loads((tmp_path/"x.json").read_text())["keys"]) == {"global.tuner.type"}

def test_save_unreadable_key_does_not_abort(tmp_path, monkeypatch):
    # FakeClient raises HelixError for one requested key; the other still saves,
    # file is valid JSON, exit 0, a warning names the skipped key.
```

- [ ] **Step 2: Run to verify they fail** — `uv run pytest tests/test_device_settings_snapshots.py -k save -v` → FAIL (command/const missing).

- [ ] **Step 3: Add `OUTPUT_LEVEL_KEYS`** to `settings.py` = `["global.out.level.qtr", "global.out.level.xlr", "global.out.level.spdif"]`.

- [ ] **Step 4: Implement `device settings save`** in `cli_device.py`: click command `save` with arg `name`, options `--keys` (multiple), `--all` flag, `--dir`, `--json`, `@_device_option`, `@_reads("globals")`. Resolve key set (default `OUTPUT_LEVEL_KEYS`; `--keys` explicit; `--all` → `settings.all_keys()`). Open `HelixClient`, loop keys reading `get_property_def`/`get_property`, per-key `except (HelixError, ValueError)` → warn + omit (don't abort), honoring the `h.sock is None` fast-fail. Write `<root>/<name>.json` once at the end. Add `_settings_snapshots_root()` mirroring `_snapshot_root()` (env `HELIXGEN_SETTINGS_SNAPSHOTS`, else `helixgen_home()/"settings-snapshots"`).

- [ ] **Step 5: Run to verify pass** — `uv run pytest tests/test_device_settings_snapshots.py -k save -v` → PASS.

- [ ] **Step 6: Add the parity row** in `tests/test_cli_parity.py`: `("device_settings_save", ["device","settings","save"], ["save", "output level"])` (adjust phrases to the help you wrote; the point is the contract stays in `--help`). Run `uv run pytest tests/test_cli_parity.py -v` → PASS.

- [ ] **Step 7: Commit** — `git commit -m "feat: device settings save — capture global settings to a named file"`.

---

### Task 2: `device settings restore`

**Files:**
- Modify: `src/helixgen/cli_device.py` (add `settings restore` command)
- Modify: `tests/test_device_settings_snapshots.py` (restore tests)
- Modify: `tests/test_cli_parity.py` (add the `settings restore` contract row)

**Interfaces:**
- Consumes: the file schema and `_settings_snapshots_root()` from Task 1; `HelixClient`, `settings.render_value`.
- Produces: nothing other tasks consume.

- [ ] **Step 1: Write the failing tests** (same `FakeClient` harness; the fake's `set_property(key, type, value)` records writes and returns True; a live value is pre-seeded so the diff is meaningful).

```python
def test_restore_writes_only_differing_keys(...):
    # file has qtr/xlr/spdif; live qtr differs, xlr/spdif match.
    # invoke restore -> only qtr written; summary says 1 changed, 2 unchanged.

def test_restore_dry_run_writes_nothing(...):
    # --dry-run: no set_property calls; diff printed; exit 0.

def test_restore_only_subset(...):
    # --only global.out.level.qtr -> only that key considered/written.

def test_restore_only_unknown_key_errors(...):
    # --only <key not in file> -> nonzero exit, names the key, no writes.

def test_restore_firmware_undefined_key_skipped(...):
    # get_property_def raises for one saved key -> skipped+warned, others apply, exit 0.

def test_restore_missing_snapshot_errors(...):
    # restore of a name with no file -> clean "no such snapshot" error, nonzero.

def test_restore_write_rejected_is_per_key_error(...):
    # set_property returns False for one key -> that key errors, others still apply.
```

- [ ] **Step 2: Run to verify they fail** — `uv run pytest tests/test_device_settings_snapshots.py -k restore -v` → FAIL.

- [ ] **Step 3: Implement `device settings restore`** in `cli_device.py`: click command `restore` with arg `name`, options `--only` (multiple), `--dir`, `--dry-run` flag, `--json`, `@_device_option`, `@_locked("globals", verb="settings restore")`. Load `<root>/<name>.json` (missing file → `click.ClickException`). Validate `--only` keys ⊆ file keys. Open `HelixClient`; for each target key: `get_property_def`/`get_property` wrapped in `except (HelixError, ValueError)` → classify as firmware-undefined skip (warn, count); compare live `.value` to saved `value`; equal → unchanged; differ and `--dry-run` → record planned change; differ and real → `set_property(key, d.type, saved_value)` + readback, `ok is False` → per-key error (continue); honor `h.sock is None` fast-fail. Print a summary line (changed / unchanged / skipped / errors) and the dry-run diff table; `--json` emits the structured result.

- [ ] **Step 4: Run to verify pass** — `uv run pytest tests/test_device_settings_snapshots.py -k restore -v` → PASS.

- [ ] **Step 5: Parity row + full suite** — add `("device_settings_restore", ["device","settings","restore"], ["dry-run", "--only"])` to `tests/test_cli_parity.py`; run `uv run pytest -q` → PASS.

- [ ] **Step 6: Commit** — `git commit -m "feat: device settings restore — reapply a saved settings snapshot (dry-run, subset)"`.

> **Landing (core):** after merge, the owner cuts the helixgen-core release (bump + `vX.Y.Z` tag → PyPI) per helixgen-core's own workflow. Note the released version for Task 3's pin.

---

### Task 3: Plugin companion — pin, skill, docs (this repo)

**Files:**
- Modify: `skills/setup/SKILL.md` (engine version pin, step 0)
- Modify: `skills/device/SKILL.md` (the save/restore workflow + any pinned-version echo)
- Modify: `skills/tone/SKILL.md`, `README.md` (pinned-version echoes, if they carry one)
- Modify: `docs/CLI.md` (document the two verbs under Global Settings)
- Test: `tests/` skill-doc checks (`python3 -m pytest`)

**Interfaces:**
- Consumes: the released helixgen-core version that ships Task 1–2's verbs.

- [ ] **Step 1: Bump the engine pin** to the new core version everywhere it appears (grep `0.105.0` / the current pin across `skills/`, `README.md`).

- [ ] **Step 2: Document the verbs in `docs/CLI.md`** under "Global Settings + Global EQ": `device settings save`/`restore`, the default output-level key set, file location, `--dry-run`/`--only`, and the out-of-scope note (phones/matrix/global-EQ).

- [ ] **Step 3: Teach the `device` skill** the workflow: after dialing in output levels, `device settings save <name>`; to reset, `device settings restore <name> --dry-run` then apply. Keep it CLI-driven (no source reading); prefix invocations with the resolved `HELIXGEN_LIBRARY` per the skill's existing convention.

- [ ] **Step 4: Run skill-doc tests** — `python3 -m pytest` → PASS (frontmatter + content checks).

- [ ] **Step 5: Commit** — `git commit -m "docs: device settings save/restore (output-level snapshots) + engine pin bump"`.

> **Landing (plugin):** this PR's version bump in `.claude-plugin/{plugin,marketplace}.json` cuts the plugin release via the workflow — do the version bump in this PR (or a follow-up) per the repo's Releasing section; the pin bump needs the core release on PyPI first.

---

## Self-review notes

- **Spec coverage:** save (Task 1), restore + dry-run + `--only` + firmware-skip + per-key errors (Task 2), file location/schema (Task 1 interfaces), plugin pin/skill/docs sync (Task 3), out-of-scope items documented (Task 3 step 2). Covered.
- **Type consistency:** `OUTPUT_LEVEL_KEYS`, `_settings_snapshots_root()`, and the file schema are named identically across tasks; restore consumes exactly what save produces.
- **Proportion:** plan ≈ spec length; code blocks are test names/assertions and signatures only — bodies left to the implementer.
- **Left to builder:** exact exception types for "firmware-undefined" classification (follow `settings list`'s `except (HelixError, ValueError)`); summary wording and `--json` shape (match existing device verbs); whether `--all` warns at capture time about unreadable keys (reasonable to just omit them).
