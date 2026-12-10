# Output-level settings snapshots — design

**Date:** 2026-12-04
**Status:** design, pre-implementation
**Repos:** engine in `helixgen-core` (new CLI verbs + tests); companion PR in
the plugin repo (engine pin bump, `device` skill, synced `docs/CLI.md`).

## Intent / why

The owner sometimes bumps the Stadium's output levels by accident (knocked a
setting at practice) and wants a one-command way to put known-good output
levels back, so computer/monitor audio sounds the way it was dialed in. Today
there is no such path: `device settings get/set` move one key at a time, and
`device backup` *reads* all global settings but `device restore` never writes
them back. This fills that gap with a small, named capture-and-reapply pair.

## Goals

- Capture the device's current output-level settings to a named local file.
- Reapply a saved file to the device, previewing the change first.
- Reapply a chosen subset of the saved keys (just one output, say).
- Survive a firmware that does not define a saved key (skip + warn, no crash).

## Non-goals / anti-goals

- **Phones level** — no `global.*` key exists (physical Volume knob / write-only
  Phones Global-EQ level). Out of scope; cannot round-trip.
- **Matrix-Mixer / USB-in-from-computer level** — readable but the write path is
  unproven over the LAN. Out of scope; a separate protocol-RE task if wanted.
- **Global EQ** (`dsp.globaleq.*`) — write-only, not readable, so it can't be
  captured. Out of scope.
- Not a replacement for `device backup`; this is a focused levels reset, not a
  whole-device photograph. Anti-goal: entangling it with the backup/restore
  destructive path.
- No group registry / plugin-defined groups. One built-in default set of keys;
  widen with explicit `--keys`/`--all`.

## Constraints

- Engine behavior lives in `helixgen-core`; the skill only drives the CLI.
- Output-level keys, readable **and** writable via the existing `global.*`
  property path: `global.out.level.qtr`, `global.out.level.xlr`,
  `global.out.level.spdif`. (No `.phones` — see non-goals.)
- Reuses the existing `device settings` read/write plumbing
  (`/PropertyValueGet` / `/PropertyValueSet`); no new protocol work.

## Approaches considered

1. **Thin `device settings save` / `restore` verb pair (chosen).** Capture
   the chosen keys to a JSON file; reapply with dry-run diff and subset
   selection. Generalizes to any readable+writable `global.*` key, defaults to
   the output-level set. Minimal new code over existing get/set.
2. **Extend `device backup`/`restore` to carry + reapply global settings.**
   Rejected: conflates a quick levels reset with the whole-device photograph and
   touches the one destructive (`--prune`) path.
3. **Pure skill loop of `settings get`/`set`.** Rejected: N slow round-trips, no
   atomic capture, no dry-run diff, fragile — and the owner asked for it in the
   CLI.

## The build

> **Verb naming:** `device snapshot` (active-tone scene) and `device backup`
> (whole-device photograph) already exist, so the capture verb is named
> **`save`**, not `snapshot`, to avoid a third meaning. The saved file is still
> called a "settings snapshot" as a concept.

### `helixgen device settings save <name> [--keys K...] [--all] [--dir D] [--json]`

- Reads the selected keys from the device and writes
  `<dir>/<name>.json` (default dir `$HELIXGEN_HOME/settings-snapshots/`,
  git-tracked like `backup`; override with `--dir` or `$HELIXGEN_SETTINGS_SNAPSHOTS`).
- Default key set when neither `--keys` nor `--all`: the three `out.level` keys.
  `--keys` takes an explicit list; `--all` captures every readable `global.*`
  catalog key.
- File schema: `{"serial": <device serial>, "firmware": <ver>, "captured":
  <iso8601>, "keys": {"<key>": {"value": <raw>, "label": <enum label or null>}}}`.
  Store the raw value (what `set` accepts); keep the label for human-readable
  diffs. Read-only on the device, no lease.

### `helixgen device settings restore <name> [--only K...] [--dir D] [--dry-run] [--yes] [--json]`

- Loads the file, reads each key's current live value, and computes the diff.
- `--dry-run` prints the diff (key, current → saved, with labels) and writes
  nothing. Without it, writes only the keys whose live value differs from saved.
- `--only K...` restricts to a subset of the file's keys (e.g. one output).
- A saved key not defined on the connected firmware: skipped with a stderr
  warning, counted in the summary, never a hard failure (mirrors how
  `device backup` treats firmware-specific keys).
- A key whose saved value the device rejects on write: reported as an error for
  that key; the rest still apply (per-key, not all-or-nothing) — surfaced in the
  summary / `--json` result. Locks nothing beyond what `settings set` already does.

### Tests (helixgen-core)

- Round-trip against a faked settings transport: snapshot writes the expected
  file; restore of an unchanged device is a no-op; a changed key is detected and
  rewritten; `--only` narrows; a firmware-undefined saved key is skipped with a
  warning, not an error; `--dry-run` writes nothing.
- CLI parity: both verbs appear in `tests/test_cli_parity.py` with their
  `--help` contracts.

### Plugin repo (companion PR)

- Bump the engine version pin (skills `setup` step 0, `device`/`tone` echoes,
  README) to the core release that ships these verbs.
- Teach the `device` skill the capture/reset workflow (snapshot after dialing in
  levels; `restore --dry-run` then apply to reset).
- Sync `docs/CLI.md` with the two new verbs under Global Settings.

## Left to the builder

- Exact JSON serialization of enum vs numeric values (follow whatever
  `device settings get --json` already emits for consistency).
- Whether `--all` snapshots are practically useful or should warn about
  write-only/undefined keys at capture time (reasonable to just capture readable
  keys and let restore skip undefined ones).
- Summary line wording and `--json` result shape (match existing device verbs).
