# Connection-retry defaults Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Absorb transient Stadium connect timeouts by retrying the `connect()` TCP preflight with bounded backoff, configurable via `preferences.json` / `HELIXGEN_*`, defaulting to current values when unset.

**Architecture:** `discovery.connect_error()` is refactored to delegate to a probe that also reports whether a failure is *retryable* (timeout class only). A new `discovery.connect_retry()` loops that probe with exponential backoff. `HelixClient.connect()` calls `connect_retry` instead of a single `connect_error`, using three new constructor kwargs. The CLI choke point `_connect(ip, port)` resolves the three values from preferences and passes them, so the dotfile tunes the content verbs; direct `HelixClient(...)` construction keeps the baked defaults.

**Tech Stack:** Python 3, stdlib `socket`/`time`/`random`, pytest + monkeypatch. No new deps.

**Spec:** `docs/superpowers/specs/2026-12-06-connect-retry-design.md` (in the plugin repo; core PR references it).

**Repos / order:** Tasks 1–2 land in `helixgen-core` (branch from fresh `origin/main`, currently 0.107.0 → release **0.108.0**). After core is on PyPI, Task 3 lands here (plugin): pin bump + resolver note + synced docs + plugin release.

## Global Constraints

- Engine code only in `helixgen-core`; never patch engine behavior from the plugin repo.
- Config resolution order (existing, keep): `HELIXGEN_<KEY>` env > `preferences.json` value > built-in default.
- No new runtime dependency; stdlib only.
- `connect_error()`'s public signature and string returns stay unchanged (existing callers/tests depend on them).
- Only the **timeout** failure class retries. `connection refused` and the macOS Local-Network-denial (`EHOSTUNREACH`/`EPERM`) classes raise on the first probe, unchanged.
- Numbers validated non-negative; bad/negative values fall back to the default rather than raising (a bad retry knob must not break every device verb).
- Runtime defaults: `attempts=4`, `base_delay=0.5`, `max_delay=4.0`. `attempts<=1` disables retry.

## Review Focus

- **`attempts=1` (and `0`)** must do exactly one probe, no sleep — the disable path. (Task 1 test.)
- **Non-timeout failure (refused) must not retry** — retrying a deterministic config error wastes the user's time. (Task 1 test.)
- **Backoff never exceeds `max_delay`** and total sleeps are bounded even with a large `attempts`. (Task 1 test.)
- **Garbage config** (`attempts="-3"`, `base_delay="abc"`) falls back to defaults, device verb still runs. (Task 2 test.)
- **Success on a later attempt** returns `None` (connect proceeds) — the whole point. (Task 1 test.)

---

### Task 1: `discovery.connect_retry` + retryable classification

**Files:**
- Modify: `src/helixgen/device/discovery.py` (refactor `connect_error`, add `_connect_probe`, add `connect_retry`)
- Test: `tests/device/test_connect_retry.py` (new)

**Interfaces:**
- Produces:
  - `_connect_probe(ip: str, port: int, *, timeout: float) -> tuple[Optional[str], bool]` — `(reason, retryable)`; `reason` is exactly today's `connect_error` string (or `None` on success); `retryable` is `True` only for the timeout class.
  - `connect_error(ip, port, *, timeout=2.0) -> Optional[str]` — unchanged return; now `return _connect_probe(ip, port, timeout=timeout)[0]`.
  - `connect_retry(ip: str, port: int, *, attempts: int, base_delay: float, max_delay: float, timeout: float) -> Optional[str]` — returns `None` on success, else the last reason after exhausting attempts. Sleeps `min(base_delay * 2**n, max_delay)` (plus small jitter) between tries, only while the reason is retryable; a non-retryable reason returns immediately.

- [ ] **Step 1: Write failing tests** in `tests/device/test_connect_retry.py`. Inject a fake probe by monkeypatching `discovery._connect_probe`, and monkeypatch `time.sleep` to record calls (no real waiting). Tests:
  - `test_retries_timeout_then_succeeds`: probe returns `("...timed out...", True)` twice then `(None, False)`; `connect_retry(attempts=4, ...)` returns `None`, probe called 3×, `sleep` called 2×.
  - `test_refused_does_not_retry`: probe returns `("connection refused...", False)`; returns that string, probe called once, `sleep` not called.
  - `test_attempts_one_disables`: `attempts=1` with a timeout probe → one call, no sleep, returns the reason.
  - `test_exhausts_and_returns_last_reason`: always-timeout probe, `attempts=3` → 3 calls, 2 sleeps, returns the timeout reason.
  - `test_backoff_capped`: always-timeout, `attempts=6, base_delay=0.5, max_delay=4.0` → every recorded sleep `<= 4.0`.

- [ ] **Step 2: Run, verify they fail** — `pytest tests/device/test_connect_retry.py -v` → FAIL (`connect_retry`/`_connect_probe` not defined).

- [ ] **Step 3: Implement** `_connect_probe` (move the try/except out of `connect_error`, set `retryable=True` only in the `socket.timeout`/`TimeoutError` branch), rewrite `connect_error` to delegate, and add `connect_retry` with the backoff loop. Jitter: `random.uniform(0, 0.25 * delay)`.

- [ ] **Step 4: Run** — `pytest tests/device/test_connect_retry.py -v` → PASS.

- [ ] **Step 5: Run the existing discovery tests** — `pytest tests/device -k discovery -q` → PASS (contract of `connect_error` preserved).

- [ ] **Step 6: Commit** — `feat(device): bounded connect-retry primitive (timeout class only)`.

---

### Task 2: Config knobs + `HelixClient` wiring

**Files:**
- Modify: `src/helixgen/preferences.py` (add `ConnectRetry` dataclass, parse under key `connect_retry`, env overrides; expose on `Preferences`)
- Modify: `src/helixgen/device/client.py` (`HelixClient.__init__` kwargs; `connect()` uses `connect_retry`)
- Modify: `src/helixgen/cli_device.py` (`_connect` resolves prefs → kwargs)
- Test: `tests/test_preferences.py` (extend), `tests/device/test_client_connect_retry.py` (new)

**Interfaces:**
- Consumes: `discovery.connect_retry(...)` from Task 1.
- Produces:
  - `preferences.ConnectRetry(attempts: int = 4, base_delay: float = 0.5, max_delay: float = 4.0)` with `from_dict`, env overrides `HELIXGEN_CONNECT_RETRY_ATTEMPTS|BASE_DELAY|MAX_DELAY`, reachable as `Preferences.connect_retry`. Invalid/negative values clamp to the default (reuse `_validate_number`; coerce attempts via `int(round(...))`, floor at the default when `< 0` or non-numeric).
  - `HelixClient.__init__(..., connect_retry_attempts: int = 4, connect_retry_base_delay: float = 0.5, connect_retry_max_delay: float = 4.0)`, stored as attributes; `connect()` calls `discovery.connect_retry(self.ip, self.port, attempts=self.connect_retry_attempts, base_delay=self.connect_retry_base_delay, max_delay=self.connect_retry_max_delay, timeout=self.rpc_timeout)`.

- [ ] **Step 1: Write failing preferences tests** in `tests/test_preferences.py`:
  - `test_connect_retry_defaults`: empty prefs → `connect_retry == ConnectRetry(4, 0.5, 4.0)`.
  - `test_connect_retry_from_file`: `{"connect_retry": {"attempts": 2, "base_delay": 1, "max_delay": 8}}` parses through.
  - `test_connect_retry_env_overrides`: `HELIXGEN_CONNECT_RETRY_ATTEMPTS=6` wins over file.
  - `test_connect_retry_garbage_falls_back`: `attempts="-3"`, `base_delay="abc"` → defaults, no raise.

- [ ] **Step 2: Write failing client test** in `tests/device/test_client_connect_retry.py`: construct `HelixClient("1.2.3.4")`, monkeypatch `discovery.connect_retry` to a recorder returning `None`, stub `_open_socket` and `get_ref` so `connect()` returns; assert `connect_retry` was called once with the client's four values (defaults). A second case: `HelixClient("1.2.3.4", connect_retry_attempts=1)` forwards `attempts=1`.

- [ ] **Step 3: Run, verify fail** — `pytest tests/test_preferences.py -k connect_retry tests/device/test_client_connect_retry.py -v` → FAIL.

- [ ] **Step 4: Implement** the `ConnectRetry` dataclass + parser + env-apply in `preferences.py` (mirror `Normalization`/`_apply_normalization_env`), the `HelixClient` kwargs + `connect()` change, and `_connect` in `cli_device.py` loading preferences and passing the three kwargs (lazy `from helixgen.preferences import load_preferences`, tolerate load failure by falling back to client defaults — a broken prefs file must not kill every device verb).

- [ ] **Step 5: Run** — the Step-3 command → PASS.

- [ ] **Step 6: Full device + preferences suite** — `pytest tests/device tests/test_preferences.py -q` → PASS.

- [ ] **Step 7: Bump version** to `0.108.0` in `pyproject.toml`; add a `changes`-registry entry if the registry requires one for device-infra fixes (check `helixgen changes --help` / existing entries — if it's tone-affecting only, skip). Update `CHANGELOG`/docs note on the new prefs keys if core keeps one.

- [ ] **Step 8: Commit** — `feat(device): configurable connect-retry (preferences + env), default 4×`.

---

### Task 3: Plugin companion — pin bump, resolver note, synced docs, release

**Repo:** this one (plugin). **Only after core 0.108.0 is on PyPI.**

**Files:**
- Modify: `skills/setup/SKILL.md` (step 0 pin `0.105.0` → `0.108.0`; one-line note that connect-retry is automatic + tunable), `skills/tone/SKILL.md` + `skills/device/SKILL.md` (echoed pin; device skill gets the resolver sub-section), `README.md` (echoed pin), `docs/CLI.md` (note the three prefs keys in the device addressing/preflight section)
- Modify: `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` (plugin version bump → next free)

- [ ] **Step 1:** Grep every `0.105.0` occurrence (`grep -rn 0.105.0 skills README.md`); bump all to `0.108.0`.
- [ ] **Step 2:** Add to `skills/device/SKILL.md` a short **resolver** sub-section: connect-retry is on by default (4 tries, 0.5→4.0s backoff), tuned via `connect_retry.{attempts,base_delay,max_delay}` in `~/.helixgen/preferences.json` or `HELIXGEN_CONNECT_RETRY_*`; **only consult it when retries are visibly failing** — repeated retries that still time out mean it isn't transient (check Remote Access / Local Network / IP record), raising the count won't help. One pointer line in `setup`.
- [ ] **Step 3:** Add the three keys to `docs/CLI.md` near the preflight paragraph (synced-from-core copy).
- [ ] **Step 4:** Run plugin tests — `python3 -m pytest` → PASS (frontmatter/content checks).
- [ ] **Step 5:** Bump both `.claude-plugin/*.json` to the next free version; commit `release X.Y.Z — pin engine 0.108.0 (connect-retry defaults)`; PR; merge (triggers release workflow).

---

## Release orchestration (process, not code)

1. Core: open PR from the worktree branch; `gh pr checks --watch`; dispatch an adversarial review subagent; fix confirmed findings; merge green.
2. Push tag `v0.108.0` → PyPI publishes.
3. Confirm `helixgen==0.108.0` is installable from PyPI (published-wheel check) before the plugin PR's pin can resolve.
4. Plugin: Task 3 PR; CI green; merge → plugin release workflow ships.
