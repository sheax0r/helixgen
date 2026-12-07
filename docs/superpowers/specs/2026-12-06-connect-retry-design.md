# Connection-retry defaults for flaky Stadium LAN — design

**Date:** 2026-12-06
**Status:** awaiting approval
**Repos:** `helixgen-core` (engine change, lands first) + this repo (companion skill/doc PR)

## Intent / why

The Stadium's LAN connection is flaky even over USB-network attach. Agents
regularly hit a transient drop — "lost the connection" / "couldn't push, can
I retry?" — and by the time they ask, the device is reachable again. One
timed-out connect currently fails the whole verb. We want a sane, bounded
auto-retry so the common transient drop is absorbed silently, configurable
via the existing dotfile, and kept out of agents' context (resolver pattern)
unless retries are actually failing.

## Goals

- Absorb transient connect/reachability drops with bounded backoff, no agent
  intervention, on by default.
- Configurable via `~/.helixgen/preferences.json` (+ `HELIXGEN_*` env
  overrides), following the existing config/resolver conventions.
- Agents mostly don't load this context; a short resolver note tells them it
  exists and when to look closer.

## Non-goals / anti-goals

- **No operation-level / write retry.** (Approach B, declined.) The retry sits
  *before* any content is sent. A dropped/timed-out write stays the caller's
  problem and keeps going through the existing confirm-by-relisting path —
  this change must never blindly resend a write. A design that re-pushes a
  preset is a failure even if it "works."
- **Only the *timed-out* failure class is retried.** `connection refused`
  (Remote Access off / not a Stadium) and the macOS `EHOSTUNREACH`/`EPERM`
  Local-Network-denial signature are deterministic config errors; retrying
  them just delays an accurate message. They keep failing fast with today's
  instructive hints.
- `device discover` keeps its own fan-out probe logic — not wrapped here.
- No new dependency; stdlib backoff only.

## Constraints

- Engine code lands in `helixgen-core` (this repo never patches engine
  behavior). Skills describe CLI behavior, so a companion PR here updates
  `skills/*` + synced `docs/` once core ships, and the engine version pin
  bumps. Release order: core → PyPI → plugin pin bump.
- Must slot into the existing per-verb TCP preflight (hgc-7he), which already
  distinguishes the failure causes.

## Approaches considered

- **A — connection/transport only (chosen).** Wrap the existing TCP preflight
  (the idempotent reachability probe every connecting verb already runs) in
  bounded exponential backoff, retrying only the timeout class. Safe by
  construction — nothing has been sent yet — and covers the "back online a few
  seconds later" case. Doesn't help a drop *mid-push*.
- **B — operation-level, reads-vs-writes split (declined).** Also retry whole
  operations: blind retries for idempotent reads, confirm-by-relisting for
  writes. More coverage, materially more risk and a bigger core change. User
  chose A.

## The design (A)

**Where:** in `helixgen-core`, wrap the per-verb TCP preflight in a retry
loop. Scope strictly to the preflight — the loop exits the moment the port is
reachable, before any OSC request goes out. (Exact function is the core
builder's call; it is the hgc-7he preflight.)

**What retries:** only the *timed out* classification. `refused` and the
macOS local-network-denial signature raise immediately, unchanged.

**Backoff:** exponential with jitter, `base * 2**n` capped at `max_delay`,
small random jitter to avoid lockstep. `attempts` counts total tries (first +
retries); `attempts <= 1` disables.

**Config** — new keys in `preferences.json`, each with a `HELIXGEN_*` env
override that wins (same precedence as `HELIXGEN_LOCK_TIMEOUT` et al.):

| preference key | env override | default | meaning |
|---|---|---|---|
| `connect_retry_attempts` | `HELIXGEN_CONNECT_RETRY_ATTEMPTS` | `4` | total preflight tries; `1` disables |
| `connect_retry_base_delay` | `HELIXGEN_CONNECT_RETRY_BASE_DELAY` | `0.5` | first backoff, seconds |
| `connect_retry_max_delay` | `HELIXGEN_CONNECT_RETRY_MAX_DELAY` | `4.0` | per-sleep cap, seconds |

Worst-case added latency at defaults ≈ 0.5 + 1 + 2 ≈ 3.5 s before a genuine
timeout surfaces — tolerable for the payoff, tunable down to `attempts=1`.

**Observability:** each retry prints one stderr line (`connect retry 2/4 after
timeout; sleeping 1.0s`) so a human/agent sees it's working rather than hung.
Final failure raises the same preflight timeout error as today.

**Skill / resolver side (this repo, companion PR):** one line in `setup` (and
`device`) noting connect-retry is automatic and tunable via those prefs/env,
plus a short resolver sub-section consulted *only when retries are visibly
failing*: "repeated retries that still time out means it isn't transient —
check Remote Access / Local Network / the IP record; raising the count won't
help." Agents otherwise leave it alone.

## Left to the builder

- Exact preflight function and how `attempts`/delays thread into it.
- Where config parsing lives (reuse the existing preferences loader; validate
  non-negative numbers, clamp nonsense to defaults).
- One runnable check: a test that a preflight raising `timeout` N-1 times then
  succeeding returns success with N tries, and that a `refused` raises on the
  first try (no retry). Monkeypatch the socket probe + `time.sleep`.

## Verification

Covered by the unit test above (no new on-the-wire behavior beyond retrying an
existing idempotent probe). A quick hardware pass against the Stadium XL —
pull the cable mid-connect, confirm a verb rides through the reconnect — is
nice-to-have, not blocking, per the "skip HW validation when tests suffice"
rule. New behavior here is a retry of an existing read-only probe, not a new
write path.
