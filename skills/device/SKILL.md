---
name: device
description: Use when the user wants helixgen presets ONTO their Helix Stadium over the network — copy a tone onto the device, remove one, reorder a setlist, back up / restore (`helixgen device copy` / `rm` / `move` / `backup` / `restore`) — or wants to TWEAK THE LOADED TONE BY HAND in the live knob editor (`device live`: the whole signal chain as knobs in a browser page). Also covers finding the device on the LAN (`device discover`), level-matching loudness (`device normalize`, `device calibrate`), on-device housekeeping (setlists, IRs, preset color + notes), and converting device content BACK into an editable `.hsp` (`device to-hsp`). Triggers on "put this on my Helix", "take this tone off my Helix", "reorder my setlist", "back up my Helix", "what changed on my device", "restore my presets", "find my Helix's IP", "normalize my tones", "calibrate my rig", "clean up my IRs", "let me tweak the knobs", "open the live editor", "dial it in by hand", "I edited this on the amp, get it back into my library".
---

# device

## Overview

This is the bridge from `.hsp` files **on disk** to **playable presets in a
device setlist**, over the LAN (no editor app). The `setup` and `tone` skills
stop at writing `.hsp`/`.md` to disk; this skill drives the physical Stadium.

**The model is file copy, not sync.** You copy one tone onto the device, remove
one, or move one within a setlist — each a single call that touches only that
preset. Nothing reconciles a whole library in the background. Separately, you can
**photograph** the device (`device backup`), read what drifted with `git diff`,
and replay a photograph onto a wiped device (`device restore`).

Three stores, three jobs. Keep them straight:

| Store | Job | Authoritative for |
|---|---|---|
| `~/.helixgen/library/tones/*.hsp` | content the user authors and owns | the source files |
| the **device** | what's loaded, and in what order | setlists, membership, order |
| `~/.helixgen/backup/<serial>/` | a git-tracked photograph | what the device held at time T |

The device is the truth about what's on the device. There is **no local intent
file** that says where a tone "should" go — that manifest is gone, and with it
the whole-library sync that existed only to enforce it.

## Invoking the CLI

The engine is the `helixgen` CLI, installed as an isolated uv tool (the
`setup` skill's step 0 provisions it: `uv tool install
'helixgen[device]==0.110.0'`). If `helixgen` isn't found or errors with a
traceback, run the setup skill's step 0 — do not improvise an install; if a
stale `helixgen` shadows the uv tool on PATH, invoke
`"$(NO_COLOR=1 uv tool dir --bin)/helixgen"` by absolute path (`NO_COLOR=1`
keeps uv from emitting ANSI inside the substitution under `FORCE_COLOR`;
plain `~/.local/bin/helixgen` is the usual fallback).

Per-invocation environment (prefix each Bash call — exports don't persist):

- **Device address — usually nothing to set (0.24.0).** Every `device` verb
  resolves the Stadium's IP through one chain: `--ip` > `$HELIXGEN_HELIX_IP` >
  the record persisted by `helixgen device discover`
  (`~/.helixgen/devices/<serial>.json`). There is **no built-in default IP**
  any more: with none of the three available, the verb **fails fast with an
  instructive error naming `device discover`** — it never stalls on a wrong
  guessed address. An **empty or whitespace-only `--ip`** (typically an unset
  shell variable that expanded to nothing) is **rejected** at parse time with a
  clear message and a nonzero exit — it is no longer silently treated as unset
  (behavior change, #77); omit the flag to fall back to the record, or pass a
  real address. See **Finding the device** below; `HELIXGEN_HELIX_IP` is
  an override for special cases, not the primary path.
- `HELIXGEN_LIBRARY` — needed by verbs that touch the block library
  (`install`/`sync` transcode `.hsp` content; `device to-hsp` uses it for the
  helixgen param-name vocabulary). `device live` itself does not need it. Same resolution as the other
  skills (see the `setup` skill's "Invoking helixgen"): honor a pre-set env
  var, else a populated `~/.helixgen/library/`, else the plugin's bundled
  `HELIXGEN_LIBRARY="${CLAUDE_PLUGIN_ROOT}/data/library"`. Carrying both
  prefixes on every call is harmless and keeps invocations uniform.
- `HELIXGEN_IRS="<dir>"` — only when the user has a custom IR directory on
  record and you're running an IR-registering fix (`register-irs`,
  `ir-scan`); otherwise the engine defaults to `<library>/irs` — inside
  whatever `HELIXGEN_LIBRARY` points at. Under the bundled-library fallback
  that is the plugin's own `data/library/irs/`, which a `/plugin` update can
  replace — so when registering IRs the user wants to keep, put them under
  `$HELIXGEN_IRS` or somewhere durable and say so (setup skill, step 0).
  (`~/.helixgen/irs/` is the legacy pre-0.26 location, read only to bridge an
  old `mapping.json` up.)
- IR verbs also write the **IR-hash cache** at `~/.helixgen/cache/irhash.json`
  — **regardless of `HELIXGEN_IRS`** (that env var doesn't relocate it). For
  a fully isolated session (tests/sandboxes), since core 0.29.0 setting
  `$HELIXGEN_HOME=<dir>` alone is enough — the cache, the locks and every
  other area follow it. `HELIXGEN_IRHASH_CACHE=<file>` (the single cache
  file), `HELIXGEN_CACHE=<dir>` (the cache directory) and `HELIXGEN_LOCKS=<dir>`
  (the device-lock lease root, see **Device locks** below) remain
  finer-grained overrides. Normal sessions can ignore this.
- `HELIXGEN_LOCK_TOKEN=<token>` — only while holding a **session lease**
  (see **Device locks** below): carry the token printed by `device lock` as
  a prefix on every covered verb, same prefix-per-call mechanism as
  `HELIXGEN_LIBRARY`.

### Where the answers live (consult these FIRST, never the source)

When you need to know *how a verb behaves*, *what a flag does*, or *what a
result means*, read it off the **contract surfaces**, in this order — never by
reading helixgen source (the engine is the uv-tool-installed package, not any
cwd checkout, so source can mislead about the live version):

1. **`helixgen device --help` and each verb's `--help`** — the authoritative
   behavioral contract (args, side effects, read-vs-write, result shape).
   `device --help` carries the device-wide mental models; per-verb `--help`
   carries everything verb-specific.
2. **`device setlist list` / `device list` + each verb's `--json` result** —
   live device state and the exact result shape a call returns.
3. **`docs/CLI.md` "Device commands"** — the full per-verb reference (every
   flag, gotcha, and hardware-validation note).
4. **`docs/helix-protocol.md`** — only for wire-level protocol questions.

This is the *resolver pattern* (backlog #14): one authoritative surface per fact,
consulted first, so you never re-derive behavior from source.

## Finding the device: `device discover` (0.24.0)

```bash
helixgen device discover [--timeout N] [--json]
helixgen device discover --forget SERIAL-OR-IP [--json]
```

One-shot discovery, **on every private interface** (core 0.55.0): mDNS first
(the Stadium advertises `_stadiumserver._tcp.local.`; the query is sent out of
each interface separately), then a bounded TCP connect-probe of each
interface's own subnet as a fallback for multicast-blocked networks. Interfaces
are tried in **tiers**: physical ones (Wi-Fi, Ethernet, dongles) first; VPN
tunnels (`utun*`, `tun*`, point-to-point) and VM/container bridges (`bridge*`,
`vmnet*`, `docker*`, …) only as a **last resort** when the physical tier finds
nothing. Link-down interfaces are skipped. Each probe range comes from the
interface's netmask (a /22 is probed as a /22), capped at 1024 addresses, and
non-private (non-RFC 1918) ranges are refused. Trust the ranges the CLI prints
over anything described here. Every candidate is confirmed with
the read-only `/ProductInfoGet` handshake before being trusted; confirmed
devices are **persisted** (ip, serial, model, firmware — plus the derived RPC
`port`, recorded **only when the device advertises a nonstandard** stream port,
observed 2001→2002 offset) into `~/.helixgen/devices/<serial>.json`. Read-only
on the device — no lock taken, nothing on the hardware changes.

- **Run it once, then work direct-to-IP.** After one successful discover,
  every device verb resolves the address from the record automatically. This
  is deliberate: the Stadium desktop app's *discovery* layer is known flaky
  while *direct-to-IP* sessions are stable, so helixgen discovers once,
  persists, and never re-discovers mid-session.
- **Re-run it when the device moves** — a new network or a fresh DHCP lease
  makes the persisted record stale (symptom: device verbs suddenly time out
  or can't connect at the recorded address). `device discover` again is the
  fix. A persisted record and a hand-passed `--ip`
  both go stale on the next DHCP lease; the record's advantage is recovery (re-running `discover` updates it in
  place, keyed by serial), not durability.
- **Multiple devices: most-recent-wins.** All found devices are listed and
  persisted; the resolver deterministically picks the **most recently
  discovered** (`ip_updated_at` desc, then serial desc) and warns when
  several records disagree. Pass `--ip` on any verb to target another
  device explicitly.
- **A VPN no longer hides the device** (fixed in core 0.55.0, hgc-094). Before
  that, discovery only looked at the default-route interface, so a VPN made it
  search the tunnel. If you're on an older engine and discover finds nothing
  with a VPN up, that's the cause: pass `--ip` or upgrade the engine (`setup`
  step 0).
- **"macOS is blocking local network access" error** (core 0.55.0, hgc-7he).
  Any device verb, or discover, can fail fast with an error naming System
  Settings > Privacy & Security > **Local Network**. Most likely that is macOS
  privacy blocking the terminal from the LAN (the socket gets `No route to
  host`). Tell the user to enable their terminal app there, then quit and
  restart the terminal, which ends this session. **If it's already enabled**,
  the device may simply be off or at a different IP — check that before
  asking for a restart. Older engines showed this as a silent `no Helix Stadium
  answered at <ip>:2002` timeout.
- **Genuinely not found?** Ask the user for the IP and pass
  `--ip <addr>` (or prefix `HELIXGEN_HELIX_IP=<addr>`) — the override slots
  above the record in the resolution chain.
- **Prune a stale record: `device discover --forget SERIAL-OR-IP`.** Removes
  the persisted `devices/<serial>.json` record whose serial or `ip` matches
  the argument, instead of discovering — use it when a device left the network
  for good. It **never touches the network**, and exits nonzero with a clear
  message (not a traceback) when nothing matches or no records exist yet;
  `--json` emits the removed record paths.
- **Nonstandard port is remembered.** When discovery sees the device advertise
  a nonstandard stream port, `--port` now defaults to the record's persisted
  RPC port (2002 unless nonstandard; the observed 2001→2002 offset) — so a
  nonstandard-port device is reached without re-passing `--port` every verb. An
  explicit `--port` always wins.

## The device model: a preset POOL + reference SETLISTS

The Stadium does not store a preset "inside" a setlist. It keeps a single
**preset pool** (container `-2`) plus named **setlists** (under `-5`) that hold
**references** into the pool. One authored tone lives once in the pool and can
be **referenced by many setlists** at once. Editing a pool preset changes it
everywhere it's referenced; removing a tone from one setlist just drops that
reference — the pool preset (and any other setlist that references it) is
untouched.

helixgen does **not** mirror this with a local intent file. The device's own
pool and setlists are the record of what is loaded and in what order — read them
with `device list` / `device setlists` / `device setlist list`. The old
`~/.helixgen/setlists/manifest.json` (desired slot + setlist memberships) and the
`device sync` that enforced it are **gone**; if you find one on a user's machine
the engine prints a one-time notice naming the three migration steps (`device
backup`, commit, delete the file) and otherwise ignores it. Do not read it, do
not convert it, do not write it.

Two things do persist locally, and neither is intent:

- `~/.helixgen/devices/<serial>.json` — the device's discovered **address**
  record (`ip`, `ip_updated_at`, `model`, `firmware`, plus `port`: the derived
  RPC port, present **only when nonstandard**; absent means the default 2002),
  written by `device discover`. Gitignored. Losing it costs one re-`discover`.
- `~/.helixgen/backup/<serial>/` — the **photograph** written by `device
  backup`: `pool/<Name>.sbe` (device bytes), `setlists/<Name>.json` (an array of
  `{name, posi}` — this is where order AND slot position are recorded; older
  backups hold a plain ordered name array, still readable), `irs/` and `device.json`.
  Git-tracked, and the input to `device restore`.

**The photograph is a record, not a control surface.** Hand-editing
`setlists/Gigs.json` changes nothing on the device. **Order is device state**, set with `--pos` on
`device copy` and with `device move`. Reading the snapshot to
answer "what did this look like last Tuesday" is exactly right; editing it to
try to *cause* a change is the one way to misuse this design.

## Device locks (0.22.0) — auto-acquired, advisory, machine-local

Every device-**mutating** verb auto-acquires a machine-local advisory lease
for its duration (lease files at `~/.helixgen/locks/<device-ip>/<scope>.lock`;
root override `$HELIXGEN_LOCKS`), so concurrent helixgen processes on this
machine never collide on the device. **The guarantee assumes every client is
≥0.22.0** — locking arrived in that version, and an older `helixgen` on this
machine takes no lease and ignores existing ones, so it collides as if locks
didn't exist. If anything other than the pinned uv tool might be driving the
device, don't rely on locks for parallelism. Read-only verbs take nothing; you don't
lock anything by hand for a single verb — it's automatic. Scopes are granular
and non-conflicting with each other: `editbuffer` (live-ops on the ACTIVE
tone: `load`/`snapshot`/`bypass`/`model`/`set-param` — plus `normalize`,
which recalls snapshots / loads presets while measuring and so holds this
scope **even in its dry-run**), `library`
(pool/setlist/content writes, incl. `install` and `setlist import-hss`),
`irs` (device IR writes: `push-ir`/`delete-ir`/`rename-ir`/`ir-prune --yes`),
`globals` (`settings set`/`globaleq set`), `all` (exclusive). Two verbs take
`library`+`irs` together: `sync` (`--exclude-irs` drops `irs`) and
`install --auto-irs` (it uploads device IRs; plain `install` is `library`
only). Full verb → scope table: `docs/CLI.md` "Device locks".

**When a verb blocks, then fails naming a holder.** On contention a verb
waits up to `$HELIXGEN_LOCK_TIMEOUT` seconds (default **30**; `0` = fail
fast), then exits non-zero **naming the holder** (label, pid, host, age).
That error means another agent/process on this machine holds the scope. The
right response is to **wait and retry, or coordinate** with whatever the
label names — it is not a malfunction, and it is **not** a reason for
`--no-lock`. Stale leases (expired TTL / dead pid) self-reclaim on the next
acquire; a live lease is never broken implicitly.

**Session leases for long multi-verb flows.** A full setlist sync session,
bulk IR housekeeping, or any flow of several mutating verbs should hold its
scope(s) across calls instead of re-contending per verb:

```bash
helixgen device lock --scope library --scope irs --label "load Gigs" --ttl 900
# prints HELIXGEN_LOCK_TOKEN=<token> — carry it on every covered verb:
HELIXGEN_LOCK_TOKEN=<token> helixgen device copy a.hsp --to Gigs --json   # IP from the discover record
# ... more verbs, same prefix ...
HELIXGEN_LOCK_TOKEN=<token> helixgen device unlock   # release at the end — token REQUIRED here too
```

- **Always pass a descriptive `--label`** — it's what other agents/users see
  when they hit your lease.
- **Carry the printed `HELIXGEN_LOCK_TOKEN` as an env prefix on every covered
  call — including the final `device unlock`.** Same-shell pid passthrough
  won't help you: each of an agent's Bash calls is a fresh shell/pid, so the
  exported token is the only reliable ownership proof (same prefix-per-call
  mechanism as `HELIXGEN_LIBRARY`). A bare `device unlock` from a later shell
  releases nothing (it reports your lease as foreign and keeps it).
- **Renewal — not `--ttl` — is what keeps the lease yours.** The
  lock-issuing shell's pid dies as soon as the call returns, and a dead-pid
  session lease is reclaimable by contenders after **120 s idle** (measured
  from its last acquisition/renewal) — `--ttl` caps the lease's lifetime, it
  does NOT extend that grace. Every token-carrying covered verb renews the
  lease, so a flow that keeps working stays covered; avoid idle gaps longer
  than ~2 minutes mid-flow, and after one, re-run the same `device lock`
  (idempotent renewal of your own scope) before the next mutating verb.
- **Token-prefixed `device unlock` when the flow ends — including failure
  paths.** Don't leave a lease to expire on its own when you can release it.
  Plain `device unlock` (with the token) releases all your leases; `--scope`
  narrows it.
- **Inspect with `helixgen device lock --status --json`** — every lease's
  scope, label, pid, host, age, TTL, live/stale, and whether it's yours.
  Read-only, always safe.

**Never pass `--no-lock` unless the user explicitly directs it.** It opts
that verb out of collision protection entirely. Likewise `device unlock
--force` breaks a live lease someone else is using — coordinate instead.

Limitations (by design): **advisory** — nothing stops a `--no-lock` caller —
and **machine-local** — direct-protocol clients on other hosts and the
Stadium desktop editor are NOT covered.

## How a tone becomes a device preset: the transcoder (no template)

helixgen installs a tone by **transcoding** its `.hsp` straight into the
device's native content format (`_sbepgsm`) and writing that into an empty pool
slot. The `.hsp` **is** a complete Line 6 preset; the transcoder just
re-serializes it — models, params, and IR references — into the on-device
encoding. **There is no template, no slot skeleton, and no coverage
precondition.** Any block chain installs at full fidelity; you never pick a
`--template` and never worry about whether some factory preset "has a
compressor slot."

The transcoder synthesizes the **full signal graph** onto the device's real
28-slot grid: serial chains, **dual-amp / dual-DSP**, **intra-flow parallel
splits**, **snapshots** (per-scene bypass + param deltas), and **footswitch/EXP
assignments** all transcode faithfully (hardware-validated byte-for-byte vs HX
Edit's own import). There is no serial-only limit any more.

### The other direction: `device to-hsp` (device content -> `.hsp`)

The transcoder now runs **backwards** too, so a preset the user made **on the
hardware or in HX Edit** is no longer a dead end:

```bash
helixgen device to-hsp <file.sbe|CID> -o <out.hsp> [--name "..."] [--author "..."]
```

The source is either a local `.sbe` (from `device backup` / `device pull` —
**wholly offline**, no device and no lease) or a device **CID** (a
non-activating read, so the user's live tone is never disturbed; the preset's
device name becomes `meta.name`). The result is an ordinary `.hsp`: `view` it,
`patch` it, `library import` it, re-`install` it.

**When to reach for it:**
- "I tweaked this on the amp — bring it back into my library."
- "What's actually in this factory preset?" — convert, then `view`.
- The user wants to edit a preset they never authored through helixgen.

**What to tell the user about fidelity.** Models, params, snapshots,
footswitch/EXP assignments, IR references, base bypass, input routing and the
full signal graph (dual-DSP, splits, dual-amp) all come back. `--verify` (on by
default) re-transcodes and reports:
- `verify: byte-exact round trip` — the normal result for anything helixgen
  installed. Nothing to say.
- a "re-transcode differs" line — **expected** when the *device* re-saved the
  preset. It is serialization convention and internal id numbering, **not
  tone**. Do NOT report it to the user as damage or data loss, and do not
  retry: the conversion is a fixed point, so converting again changes nothing.

**Two things are dropped, with a warning on stderr:** Command Center commands
and MIDI CC controller bindings. If you see those warnings, tell the user
plainly that those assignments did not survive and will need re-authoring.

Float values read back **widened from the device's float32** (`0.15` arrives as
`0.15000000596046448`). That is the value the device actually held — it is not
drift, and it re-encodes identically. Don't "fix" it.

## The default path: copy the file onto the device

For "get my tones onto the Helix" — one call per tone, no preparation:

```bash
helixgen device copy <tone.hsp> --to <setlist> [--pos N] [--json]
```

That is the whole flow. The preset's name comes from the file's `meta.name`; you
do not pass it, and you do not register anything first.

- **It upserts.** If a preset of that name is already in the target setlist, its
  content is updated **in place** (a non-activating write — the player's live
  tone is not disturbed). Otherwise the tone is pooled and referenced at `--pos`,
  appending when `--pos` is omitted. So re-copying an edited `.hsp` is how you
  push a revision; there is no separate update verb and no hash bookkeeping.
- **IRs upload by default.** The tone's referenced IRs go up first, so cabs
  resolve immediately. `--no-irs` opts out (only when you know they're already on
  the device). A copy that left a cab silent would be a broken copy, so this is
  on by default — the reverse of the old `install --auto-irs`.
- **The setlist must exist on the device.** If it doesn't, create it first:
  `helixgen device setlist create <name>`. The error names this verb too.
- **Omit `--to`** to put the tone in the pool with no setlist reference.
- **`default_setlist` preference.** When the user asks to copy a tone onto the
  device without naming a setlist and `~/.helixgen/preferences.json` has
  `default_setlist` set, use it as `--to` (say which setlist in one clause so
  they can redirect). A setlist the user names this request always wins over the
  preference; with neither, fall back to the pool (`--to` omitted).

Removing and reordering are the same shape — name-addressed, one preset each:

```bash
helixgen device rm <name> --from <setlist> [--also-pool] [--yes]
helixgen device move <name> --in <setlist> --to <N>
```

`rm` drops the setlist's reference; the pool preset survives (and stays available
to every other setlist that references it) unless you pass `--also-pool` — and
even then it refuses, naming the holders, if another setlist still references it.

### Names are identity, and ambiguity is an error

A preset is addressed by its **display name**, matched inside the target setlist
first, then the pool. Device names are not guaranteed unique — a user who
organised their Helix by hand may well have two presets called `Dream On`.

When a name matches more than one preset, the verb **fails and prints the
competing cids**. It does not guess. Pass `--cid <n>` to disambiguate, or rename
one of them (`device rename`). Treat that error as information, not an obstacle:
it is the design refusing to write to the wrong preset.

### Don't front-load analysis

Everything you'd "analyze" before copying is either done for you or reported by
the call itself. Concretely:

- **Never read or parse `.hsp` bytes** — no `json.loads` on the file, no
  magic-stripping script. If you genuinely need a tone's contents, use `helixgen
  view`. You do not need it to copy.
- **Don't `view` every tone up front** to bucket them. Copy them; the per-call
  `errors[]` is the only bucket that matters.
- **Don't look for a template.** There are none — the transcoder is
  template-free.

## The mic input: preset routing vs device globals

A vocal mic is audible only when some path's input is re-jacked to it — there
is no "send the mic to the outputs" global. That routing is **per preset**
(`"input": {"source": "mic"}` in a recipe, or
`helixgen patch <f>.hsp -` with `{"op": "set_input", "path": 1, "jack": "mic"}`),
and on most presets the second DSP path is free for it: the stock chassis
ships it enabled, fed from Guitar In 2, with no blocks in it.

`"path"` is 0-based — `1` is the Stadium's "Path 2". Before re-jacking a path,
check it is genuinely free with `helixgen view <f>.hsp`: `paths[1]` must carry
no blocks, **and** no other path's `output.to` may name it (`path2a`,
`path2b`, `path2a_b`). A path carrying blocks is somebody's second amp, and
taking its input silences that amp — `set_input` itself does not check.
`set_input` writes no `LowCut`; set it afterwards with
`helixgen set-param <f>.hsp input lowcut 80 --path 1`.

What is NOT preset state, and cannot be fixed by any recipe:

| Setting | Key (page `ins-outs`) |
|---|---|
| Mic preamp gain | `global.in.mic.gain` (0–65) |
| Phantom power | `global.in.mic.phantom` |
| Global low cut | `global.in.mic.lowcut` (19.9–400 Hz) |

Read them with `helixgen device settings get <key>`, set with `settings set`.
A mic path that plays silent is nearly always the gain sitting at 0.

**Never turn phantom power on unprompted.** It is off by default; a condenser
mic needs it, a dynamic (SM58-type) does not, and it can damage a ribbon mic.
Ask which mic, and let the user flip it.

If the user wants this on every preset rather than one, that is the
`mic_input` preference in `~/.helixgen/preferences.json`, applied at generate
time — see the `tone` skill.

**Recording over USB (OBS/DAW) — the `usb_taps` preference.** A user whose
recording software listens to dedicated USB pairs (guitar 3/4, mic 5/6) rather
than the main mix on 1/2 hears NOTHING from a tone without taps. With
`"usb_taps": {"guitar": "3/4", "mic": "5/6"}` in `~/.helixgen/preferences.json`
every `.hsp` helixgen writes — `device to-hsp` included — gets them
automatically (stderr: `usb_taps: … added`, or `USB taps NOT added` + reason).
Retrofit tones written earlier BEFORE copying them to the device:
`helixgen usb-taps --library` (dry run: added / present / skipped), then
`--apply`. A `skipped` tone (lane 0 full) stays silent on those pairs — tell
the user rather than copying it as if it were fine.

## When the device gets flaky — re-run, then reboot

The Helix Stadium's network stack drops connections intermittently — a call may
fail partway or the device may stop responding. This is expected, and the verbs
are built for it: they **auto-reconnect (bounded)** on a dropped RPC, and `copy`
is **idempotent** (re-copying an already-current tone is an in-place update to
identical bytes), so:

> **If a call fails or the device stops responding, just re-run the exact same
> call.** **If it keeps dropping across several re-runs, tell the user to REBOOT
> the Helix** (power-cycle / restart it) — that reliably clears the wedged
> network stack. Then re-run once more.

Don't treat a dropped connection as a tone failure or start diagnosing the
protocol — re-run first, reboot second.

**Connect-time retry is also automatic** (engine ≥ 0.108.0): a transient
*timeout* while opening the connection is retried with backoff before a verb
gives up, so the "it was back a second later" drop usually never surfaces.
Defaults — 4 tries, 0.5→4.0 s backoff — are sane; **leave them alone**. They
are tunable only if you need to: `connect_retry` in `~/.helixgen/preferences.json`
(`attempts`, `base_delay`, `max_delay`) or `HELIXGEN_CONNECT_RETRY_ATTEMPTS` /
`_BASE_DELAY` / `_MAX_DELAY`. **Reach for these only when retries are visibly
failing** — and if they keep timing out, the problem isn't transient (device
off, wrong IP, Remote Access disabled, or the macOS Local-Network block above):
reboot or fix the cause, don't raise the count. A *refused* or Local-Network
error is not retried at all (it's deterministic), so bumping `attempts` does
nothing for those.

## When to use

- User wants authored preset(s) **on the device** ("put White Limo on my Helix",
  "copy these onto the Stadium").
- User wants a tone **off** the device, or a setlist **reordered**.
- User wants to **back up** the device, see **what changed** on it, or **restore**
  it.
- A generated preset "isn't loading on the device" and you need to re-copy it.
- User wants to **tweak the loaded tone by hand** — knobs, switches, bypass —
  and hear it as they go: start `device live` (see "The live chain editor").
- User wants a preset they made **on the amp or in HX Edit** brought back into
  their library as an editable `.hsp` — `device to-hsp` (see "The other
  direction" above).

When NOT to use:
- Designing or editing a tone — that's `tone` / the surgical-edit verbs. Author
  the `.hsp` first, then come here to copy it.
- Read-only device questions ("what's on my Helix?") — just run
  `helixgen device list` / `device setlists` directly.

## Red flags — STOP, you are going off the rails

If you catch yourself doing any of these, stop:

- Writing a script that reads/parses `.hsp` files (`open(...).read()`,
  `json.loads`, stripping the `rpshnosj` magic). **Never parse `.hsp` bytes.**
- Running `helixgen view` on many/all tones to classify them before copying.
- Listing, reading, or loading factory presets "to find a template" or "to check
  coverage" — **there are no templates**; this is pure wasted work.
- Reaching for `device sync`, `device add`, `device unsync`, `device setlist
  add`, or `helixgen register`. **These verbs no longer exist.** Copy the file.
- Reading, writing, or migrating `~/.helixgen/setlists/manifest.json`. It is
  dead. If one is present, the migration is `device backup` → commit → delete.
- **Hand-editing `backup/<serial>/setlists/*.json` to change the device.** The
  snapshot is a photograph; editing it changes nothing. Use `device move`.
- Reading helixgen source to predict a verb's behavior instead of its `--help`.
- Diagnosing a dropped connection instead of just re-running (then rebooting).

## Why a copy fails

Because a copy is a faithful, template-free transcode, most tones just land. A
copy fails for one of a small, concrete set of reasons:

- **`could not resolve helixgen model 'X'`** — a block model has no device
  equivalent in the bridge. That tone isn't installable as-is; report it.
- **ambiguous name** — two presets share the name. The error lists the competing
  cids; pass `--cid`, or rename one. See "Names are identity" above.
- **unregistered IR** (cab silent / "No Model" after the copy) — the referenced
  IR isn't on the device and isn't in your local `mapping.json`, so it can't be
  uploaded. `register-irs` the WAV (or import it in HX Edit), then re-copy.
- **setlist not on the device** — `device setlist create <name>`, then re-copy.
- **`SFTP connect to hedit@<ip> failed: Authentication failed.`** — firmware
  1.4 needs a one-time `hedit`-key capture to `~/.helixgen/id_hedit` (hgc-6r5.11;
  see the IR section). Run `helixgen device link-key` (macOS), or import the WAV
  in the Stadium app, then re-copy. Not a network flake; don't retry.
- **`ir_cap`** — the device's 2048-IR limit; free space, then re-copy.
- **dropped connection / device unresponsive** — not a tone failure at all; the
  flaky network stack. Re-run; reboot the Helix if it persists.

(Dual-amp, parallel splits, snapshots, and footswitch/EXP assignments all
synthesize faithfully — no quarantine needed.)

## The tools

### Read what's on the device

```bash
helixgen device setlists                  # setlists on the device
helixgen device setlist list [<name>]     # a setlist's presets, IN ORDER
helixgen device list [--setlist <name>]   # pool presets (or a setlist's references)
helixgen device active [--json]           # what the player has selected right now
```

All read-only, no lock. **These are the authority on membership and order** —
there is no local file to consult, and nothing to keep in agreement. A tone is on
the device if the device says so.

### Device-side setlist management (create / rename / delete / duplicate)

```bash
helixgen device setlist create <name>          # new empty setlist ON the device
helixgen device setlist rename <old> <new>     # renames on the device
helixgen device setlist delete <name> --yes    # references die; pool presets NEVER deleted
helixgen device setlist duplicate <src> <dst>  # copies references; auto-creates <dst>
```

- **Delete never orphans:** removing a setlist kills only its references —
  every pool preset stays, still available to other setlists. Confirm with the
  user before a delete (no undo).
- **Duplicate shares, it doesn't copy:** both setlists reference the same pool
  presets, so editing a tone changes it in both.

### Importing / exporting a `.hss` setlist-bundle (EXPERIMENTAL)

```bash
helixgen device setlist import-hss export.hss --list          # offline: what's inside? (shows payload format)
helixgen device setlist import-hss export.hss --dry-run       # preview the device write
helixgen device setlist import-hss export.hss                 # install + reference into a setlist
helixgen device setlist import-hss export.hss --setlist Gigs  # override the destination setlist name
helixgen device setlist export-hss Gigs out.hss               # export a DEVICE setlist to a .hss bundle
```

- A `.hss` is the Stadium **app's** "export setlist" file — a different input
  than anything else this skill covers (not an authored `.hsp`, though a filled
  slot **embeds** one). `--list` is always safe to run first (fully offline);
  it now shows each filled slot's payload format (`hsp`/`sbepgsm`) and the
  preset name (read from the embedded `.hsp`'s `meta.name`). The write path
  **transcodes** each filled slot's `.hsp` to device content, installs it into
  the pool, and references it into a device setlist (created if absent) in
  bundle order. Imported presets live only on the device — there is no local
  `.hsp` behind them, so to get one into the user's library, pull it back with
  `device to-hsp <cid>`. Nothing local records the import, and nothing will
  later strip the references: without a reconcile, an import is just a set of
  device writes that stay put.
- **A slot whose model this engine can't transcode fails loudly** (core 0.55.2):
  the per-slot error names the unresolved model, `--dry-run` marks it `would
  FAIL`, and if no slot is importable the destination setlist is not created.
  It used to drop the block silently.
- **NOT idempotent on retry.** Re-running an import after a partial failure
  installs + references the already-succeeded slots AGAIN (duplicate pool
  presets + references). Before retrying, delete the setlist and the
  orphaned pool presets — or import into a fresh setlist. (Dedupe-on-retry
  is future work; backlog #31.)
- **`export-hss`** builds a `.hss` from a device setlist, embedding each
  referenced preset's **local `.hsp`** (resolved by preset name via the tone
  library) — mirroring how the app embeds a `.hsp` per preset. A referenced
  preset with **no local `.hsp`** (device-born / untracked) is **skipped**
  with a warning: helixgen has no device-content → `.hsp` converter (backlog
  #31 residual), so only tones the tone library backs export. The container
  framing (header, gzip header, ustar layout) is byte-faithful to a real app
  export; two benign envelope differences remain — the gzip DEFLATE stream
  (non-zlib app encoder) and compact vs pretty `.hsp` JSON (helixgen embeds
  compact; both re-import fine).

### IR maintenance (delete / rename / prune) + preset info

```bash
helixgen device list-irs [--json]                    # IRs ON the device; --json rows include `file`
helixgen device pull-ir <file-basename> <out.wav>    # download an IR by its on-device file basename
helixgen device delete-ir <name-or-hash> --yes [--force]   # registry entry + backing .wav (refuses while on-device tones reference it)
helixgen device rename-ir <name-or-hash> <new-name>  # display name only; hash keeps resolving
helixgen device ir-prune                             # DRY-RUN report: referenced / protected / orphans
helixgen device ir-prune --yes [--force] [--ignore-warnings] [--only <name-or-hash>]
helixgen device set-info <cid>... --color green --notes "..."   # batch color + notes
```

- **`pull-ir` takes the on-device `.wav` file basename, not the display
  name** — discover it via `device list-irs --json`, whose rows include
  `file` (0.21.0). `rename-ir` changes the *display* name only, so a renamed
  IR still downloads under its original upload basename (and its hash keeps
  resolving in presets).
- **`ir-prune` is dry-run by default.** Always run the dry-run first and show
  the user the `orphans` / `protected` lists — and any `warnings` (local
  tones whose recorded `.hsp` couldn't be read) — before executing.
  `protected` IRs are referenced by local off-device tones — they need
  `--force` and a deliberate user choice. Proceeding despite `warnings` is a
  **separate** consent, `--ignore-warnings` (don't reach for `--force` for
  that). A prune that aborts naming a **dangling** setlist reference means a
  setlist still points at a deleted preset — re-sync that setlist (or drop the
  entry) and retry.
- An IR referenced by any preset ON the device (or by the live edit buffer)
  is never a prune candidate. Execute mode re-verifies the plan right before
  deleting and aborts if the device listings changed — just re-run.
- **`delete-ir` is fail-closed (0.80.0).** Before deleting it sweeps the device
  USER pool and **refuses** (non-zero exit, nothing deleted) while any on-device
  preset still references the IR — or while any preset can't be read to check (an
  untranscode failure counts as a possible referencer, not a free pass). The
  message names the referencing tones. Clear them first — the `device live`
  drawer's **IRs tab** does it in place (**"Used by…"** → **"Remove N tones from
  device"**, device-only; the local `.hsp` library is untouched) — or pass
  `--force` to delete anyway.
- **`delete-ir --force-wedge`** exists only for the wedged file-only state (a
  hash whose file still resolves but has no registry entry, after a delete →
  quick re-import). Never use it on an IR you just imported — the listing may
  merely be lagging. If a plain delete-ir errors suggesting the flag, wait a
  minute and retry without it first.
- `set-info` colors: `auto, white, red, dark orange, light orange, yellow,
  green, turquoise, blue, violet, pink, off` (or a raw index 0-11). Notes are
  written without activating the preset.

### Copy / remove / move — the write verbs

```bash
helixgen device copy <tone.hsp> --to <setlist> [--pos N] [--no-irs] [--cid N] [--json]
helixgen device rm <name> --from <setlist> [--also-pool] [--cid N] [--yes] [--json]
helixgen device move <name> --in <setlist> --to <N> [--cid N] [--json]
```

Each touches exactly one preset. There is no whole-library reconcile, and nothing
walks presets you didn't name.

**`copy`** — upsert by `meta.name`. Existing name in the target setlist ⇒
non-activating in-place content update; otherwise pool + reference at `--pos`
(append when omitted). Uploads the tone's IRs first unless `--no-irs`. Omit
`--to` for a pool-only copy. Result:
`{ok, action: "created"|"updated", name, cid, pool_cid, posi, setlist, irs, errors}`.

**`rm`** — drops the setlist reference. The pool preset survives unless
`--also-pool`. **Never orphans:** if another setlist still references that pool
preset, `--also-pool` **fails and names the holders** rather than deleting it —
remove it there first. The setlist reference you asked for is still dropped.

**`move`** — repositions within a setlist's reference order. This is a **device**
reorder; it takes effect immediately and there is nothing local to update
afterwards. On Stadium firmware 1.4+ a setlist is a fixed grid of 128 slots
that can have gaps, and `--to` is the **slot position the preset lands on**
(0..127; 0 = 1A, 3 = 1D), not an index into the listed presets; the presets
between the old and new position shift one place, gaps included. A setlist move
is refused if the device's firmware version can't be read. On older firmware
`--to` keeps its old index meaning. The pool keeps index semantics.

All three take the `library` lock scope (`copy` adds `irs` when uploading IRs) —
auto-acquired, nothing to do by hand for a single call. For a longer session
(many copies, plus IR housekeeping), take a session lease first — see
**Device locks**.

> The old `device sync`, `device install`, `device add`, `device unsync`,
> `device setlist add`/`remove`/`create-local`/`sync-on`/`sync-off`,
> `device library`, `device slots`, and `helixgen register` are **gone**.
> `copy` replaces `install`; `rm` replaces `delete <cid> --setlist`; `move`
> replaces the manifest-mediated reorder.

### Back up, diff, restore

```bash
helixgen device backup [--dry-run] [--json]
helixgen device restore [--from <git-ref>] [--setlist <name>] [--prune] [--dry-run] [--yes]
helixgen device decode <file.sbe|-> [--indent N]
```

**`backup`** photographs the device into `~/.helixgen/backup/<serial>/` —
`pool/<Name>.sbe` (the device's own content bytes), `setlists/<Name>.json` (an array of `{name, posi}` — order and slot position; older backups are a
plain name array, still readable), `irs/<irhash>.wav` + `irs/index.json`, and
`device.json`. Read-only on the device, non-activating (the player's live tone is
never disturbed), no lock. Unchanged files are not rewritten, so a re-run
produces a clean `git status`.

**`backup --dry-run` is your diff against the live device** — it reports exactly
what would change and writes nothing. There is no separate diff verb. To diff
against history instead, use git: `git -C ~/.helixgen diff`. Backup wires a
textconv on first run so `.sbe` renders as readable JSON in those diffs (that's
what `device decode` is for — a lossless native dump, no transcoder involved).

**`restore`** replays a photograph: pool content first, then setlist order. It
prints the diff and confirms before touching anything; `--dry-run` shows the plan
without applying. Additive-and-update by default. It puts each setlist reference
back at its **recorded slot position**: a misplaced reference is moved add-first
(the new reference goes in, then the old one comes out), so a failure mid-way
leaves a preset listed twice, never missing — re-run restore and it converges. A
slot held by a preset that isn't in the photograph is refused unless `--prune`.
A backup with gaps can't be restored onto firmware older than 1.4 (refused with
a message).

> **`--prune` is the one destructive path in this skill.** It deletes device
> presets that are absent from the snapshot. Always show the user the
> `--dry-run` plan and get explicit confirmation before running it. There is no
> undo on the device.

**IRs in a backup are self-sufficient.** The device's own processed IRs are
pulled (~32KB each), so a restore doesn't depend on the user still having the
source WAVs — paid-pack IRs come back without the pack. Collection takes the
union of `device list-irs` and every `irhash` actually referenced by a pulled
preset, then verifies each file's MD5 against its hash; the device's IR listing
cache is known to go stale (#38), so listing alone would silently under-collect.
Anything that can't be pulled or fails verification is reported in
`irs.missing[]` with a reason — never silently dropped.

### Snapshot + restore Global Settings — the "put my levels back" verbs (0.109.0)

Separate from `device backup` (which photographs presets / IRs / setlists):
these snapshot a set of **Global Settings** to a named local file and reapply
them later — for a setting knocked out of place, the usual one being **output
levels** bumped by accident (e.g. at practice).

```bash
helixgen device settings save <name>                # default capture: output levels
helixgen device settings restore <name> --dry-run   # preview the diff, write nothing
helixgen device settings restore <name>             # apply only the keys that differ
```

- **`save`** captures the chosen `global.*` keys to
  `~/.helixgen/settings-snapshots/<name>.json` (override the dir with
  `$HELIXGEN_SETTINGS_SNAPSHOTS` or `--dir`). The **default set is the output
  levels** `global.out.level.{qtr,xlr,spdif}`; `--keys` picks an explicit set,
  `--all` grabs every readable key. Read-only on the device, no lock. A key the
  firmware can't read is skipped with a warning — the file is never half-written.
- **`restore`** reads each saved key's live value and writes back **only the
  keys that differ**. It writes to the device (takes the `globals` lock), so
  **run `--dry-run` first and show the user the diff** before applying. `--only
  <key>` restores a subset (e.g. just the XLR level). A saved key the current
  firmware doesn't define is skipped with a warning; a rejected write is a
  per-key error that doesn't abort the rest; a connection lost mid-restore stops
  with an **incomplete** report and a nonzero exit (never a silent half-restore)
  — if that happens, just re-run, it reapplies only what still differs.

**What it can NOT cover — be honest with the user:** the **phones / headphone
level has no `global.*` key** (it's the physical Volume knob), so this does
*not* reset headphone volume. Neither the Matrix-Mixer / USB-in-from-computer
level nor Global EQ round-trips (write path unproven / write-only). "Reset my
levels" here means the three hardware **output** levels (1/4", XLR, S/PDIF) — if
what the user bumped was headphone volume, tell them this can't restore it.

### Naming a setlist

The verbs that take a setlist — `device copy --to`, `rm --from`, `move --in`,
and `--setlist` on `device list` / `create` / `save` / `push` / `restore` —
accept `user` (the preset **pool**, the default), `factory` (read-only), or a
**real device setlist display name, case-insensitive** (e.g. `--to Gigs`). Read
verbs operate on that setlist's **references**; write verbs put the content in
the pool and add a reference at `--pos`. (There is no special `throwaway` token
— target a real setlist by its name.)

### The live chain editor: `device live` (0.60.0) — hand the knobs to the human

When the user wants to **dial a tone in themselves** — "let me tweak it", "open
the knobs", "I want to adjust this by ear", or they keep asking for small
changes one at a time — do **not** run a string of `set-param` calls. Start the
editor and get out of the way.

**Before you start it — the page edits whatever is ACTIVE on the device.**
`device copy` does not load anything, so "I just copied the tone" does not mean
the user is hearing it. Run `helixgen device active --json`: if it is not the
tone they mean, `device load <cid>` it (or have them select it) first — and if
you just re-copied a revision of the *active* preset, load it again too, or
the page shows (and Save would write back) the old revision.

```bash
helixgen device live --no-open     # LONG-RUNNING. Prints `live editor: http://127.0.0.1:<port>/` once it is up
```

- **Run it in the background** — it serves until it is stopped (Ctrl-C /
  SIGTERM). The `live editor: http://127.0.0.1:…/` line appears a few seconds
  after start (it connects and reads the tone first). **Never hand over a URL
  you have not seen printed.** If the process exited instead, read its error:
  it needs a reachable device on **firmware 1.4 or later** (on older firmware
  fall back to `set-param`), and a free port — "could not serve the page … is
  another `helixgen device live` already running?" *probably* means one is:
  check that `http://127.0.0.1:8765/state` answers before reusing it,
  otherwise re-run with `--port-http 0` (picks a free port).
- **Do not start it with `HELIXGEN_LOCK_TOKEN` set**, and release any
  `device lock` session you hold first (`device unlock`): a session covering
  `editbuffer` or `all` makes the page refuse every knob ("locked by …"), and
  one covering `library` makes it refuse Save — at the end, after the user has
  done all the work.
- Give the user the URL; where you can open a browser view for them (the
  Claude desktop app's browser pane), do.
- **How it opens (0.61.0):** by default `device live` opens in a standalone,
  chromeless app window with its own profile — no `127.0.0.1` URL in the user's
  browser history — and closing that window stops the editor. `--browser` opens
  a tab in their default browser instead. `--no-open` (the agent/background
  path) is unchanged: it prints the URL and opens nothing.
- **Then stop.** The human turns the knobs. Do not narrate the page, do not
  poll it, do not re-read params to "check on" them.
- **What it is:** the ACTIVE tone as a signal chain — every block of every DSP
  path, input and output blocks included, parallel sections as side-by-side
  lanes between their split and merge — each parameter a knob, switch or list
  showing the same numbers as the Helix screen, a bypass switch per block,
  undo/redo (Ctrl/Cmd+Z, Ctrl/Cmd+Shift+Z). **Every control writes to the
  device immediately** and is heard at once, and the page follows the device: a
  knob turned on the hardware, a footswitch, a snapshot or preset switch all
  show up on it.
- **Switch snapshot or preset from the page (0.61.0):** the page can now change
  the active snapshot and load a different preset itself — not only follow
  changes made on the hardware. Loading a preset while there are unsaved edits
  prompts Save / Discard / Cancel first.
- **Adjective search (0.61.0; two-colour since 0.62.0):** a search box takes a
  tone adjective (type-ahead over known adjectives) and highlights the knobs in
  active (non-bypassed) blocks that affect that quality, dimming the rest. Each
  lit knob is coloured by which way to turn it for *more* of the quality —
  **green = turn up, pink = turn down** — with a matching ↑/↓ arrow and a legend;
  a match with no fixed direction stays neutral blue. It points at the real knobs
  to turn — it is not a dial.
- **Heard is not saved. Nothing is stored until the user presses Save on the
  page** (it shows *Unsaved* until then, and `device active --json` reports
  `"edited": true`). Unsaved tweaks live only in the device's edit buffer:
  **`device load` — or any verb that loads a preset — discards them, and
  `device to-hsp` does not return them** (it reads the stored preset). Stopping
  the editor does not save. So while `edited` is true: load nothing, convert
  nothing, copy nothing — ask the user to press Save (or confirm they want the
  changes dropped). "Load the next tone and the page follows" is true, and it
  throws away whatever was unsaved.
- **Save on the page saves on the DEVICE only** — the hardware's own Save, in
  place, into the user preset that holds the tone (for a tone loaded from a
  setlist, the pool preset its setlist entry points at — so it changes in every
  setlist that has it). **The tone library is not updated**, which leaves the
  library `.hsp` **stale**: a `device copy` of it would **overwrite what they
  just dialed in**. Close that gap yourself, **as soon as the user says they
  are done and has saved — do not leave it for later** (a later session will
  not know):

  ```bash
  helixgen device active --json                      # need "edited": false; take "pool_cid" (NOT "cid")
  helixgen device to-hsp <pool_cid> -o <the tone's library .hsp>
  ```

  (`pool_cid` matters: for a tone loaded from a setlist, `cid` is the setlist
  entry, not the preset.) Then say so in one line — the library copy now
  matches the device.
- **Library drawer (0.77.0; tabbed since 0.80.0).** `device live` also carries
  the tone + IR **library drawer** (browse / diff / reconcile library vs device),
  split into **Tones / Setlists / IRs** tabs; `/helixgen:live` is the launcher for
  the whole workspace. After a Save, the drawer's **pull ←** on the stale row
  reconciles the library copy, so the manual `to-hsp` above is now the fallback,
  not the only path. The **IRs tab** shows each IR's **"Used by…"** (which
  on-device tones reference it) and a guarded **"Remove N tones from device"** /
  delete.
- **If Save is refused** ("only a user preset can be saved in place" — a
  factory preset): the tweaks are still only in the edit buffer. Load nothing.
  `helixgen device save` stores the edit buffer as a NEW preset (see its
  `--help`); `to-hsp` that preset.
- **It does not hog the device (0.79.0).** It takes a device lock only for the
  instant each write runs — `editbuffer` for a knob (released ~2 s later),
  `library`/`irs` for a drawer copy or IR push — and holds **nothing** for the
  page's lifetime. So your other work keeps running while the page is open: an
  agent can `generate` tones and `device copy` / `push-ir` them onto the device,
  and the drawer picks those writes up live (its badges refresh, no reload).
- **What it cannot do:** add, remove or move a block, or swap a model (that is
  still the `tone` skill's edit verbs + `device copy` — after pulling the
  device's version back as above). Trails (spillover) On/Off is available as a
  per-block set-control on delay/reverb blocks (core 0.102.0).
- When the user is done (and the library is back in step), stop the background
  process.

### Live ops on the ACTIVE tone (blocks / params / bypass / model / set-param)

For interactive, immediately-audible tweaks to whatever tone is live on the
device. These edit the **live edit buffer** — audible at once, volatile (not
written to the preset until saved):

```bash
helixgen device blocks [--json]                  # edit buffer's blocks + their (path, block) coordinates
helixgen device params <path> <block> [--json]   # one block's params: pid, name, CURRENT raw value, type, range
helixgen device bypass <path> <block> <on|off>   # bypass/enable a block live
helixgen device model <path> <block> <model>     # swap a block's model live (same category only)
helixgen device set-param <path> <block> <pid> <value>   # set one param live (value in RAW units)
```

- **Block coordinates are the DSP grid slot exactly as `device blocks` prints
  them** — pass them to `bypass`/`model`/`set-param`/`params` **unchanged**.
  The grid is 0–27 and **not necessarily contiguous** (output blocks sit at
  slots 13/27), so never derive a coordinate from a block's list position —
  the pre-0.21.0 computed-index translation rule is dead (see the CLI.md
  live-ops erratum). An op at
  a slot holding no block is *silently* ineffective (a `set-param` write is
  dropped with no ack; a bypass toggle may still echo) — an echo is not
  proof an op landed; read back with `device params` or watch
  `device meters`.
- **Discover pids with `device params <path> <block>` — never guess.** It
  lists each param's numeric pid, name, current value, type, and range.
- **Param values are in RAW units** — dB, Hz, 0–1 knob positions, enum ints,
  exactly as `device params` reports them — **not** normalized 0–1.
- **Lists and switches work as of 0.60.0.** `set-param` now sends each param
  in its own wire type; before that, an enum/int or on-off param was silently
  dropped by the device (no error, no change). For a switch pass `0`/`1`; for
  a list pass the enum int `device params` shows.
- **Live ops hit whatever preset the player has ACTIVE.** Before mutating,
  read `helixgen device active [--json]` — the device's active preset (cid +
  name + pool slot; it tracks the player's own panel selection too). When
  the work is done (or if the session loads other presets via
  `device load`/install/sync), restore the player's selection with
  `device load <cid>` using the cid you noted.
- **`device load` discards unsaved edits.** `device active --json` reports
  `"edited": true` when the edit buffer holds changes nobody has saved — the
  player's own knob-turning on the hardware or in `device live` included.
  Check it before loading anything, and ask before throwing their work away.

### Loudness: `device measure` (0.22.0) + `device normalize` (0.23.0; library recording 0.26.0, loop source 0.27.0, USB capture + protocol profile 0.35.0)

```bash
helixgen device measure [--seconds N] [--min-playing N] [--source input|loop] [--json]   # read-only
helixgen device calibrate [--stimulus FILE] [--volume N] [--guitar SLUG] [--json]        # sample mode setup
helixgen device normalize <preset.hsp> [--json]                      # snapshot scope, DRY-RUN
helixgen device normalize --setlist <name> [--json]                  # setlist scope, DRY-RUN
helixgen device normalize <preset.hsp> --yes                         # write trims to the LOCAL .hsp
```

#### The three connections — state these before anything else

The single most confused part of this whole procedure. Say which link does
what BEFORE asking the user to plug anything in.

| Link | What it carries | Needed for normalization? |
|---|---|---|
| **LAN — WiFi or Ethernet** | Every `device` verb: mDNS `_stadiumserver._tcp` discovery, RPC control on port **2002**, ZMQ/msgpack — plus the `/dspEvent` telemetry burst on port **2003**, which is where **the loudness meters arrive**. Both are this one link. | **ALWAYS.** There is no USB control transport in helixgen. |
| **Analog audio out → 1/4" Inst 1** | A recorded stimulus played from the computer into the instrument jack. | Only in **`sample`** mode. |
| **USB audio** | The Stadium's processed output recorded back to the computer (ch 1/2 processed, ch 7 DI tap, ch 3–6 silent). | Only for **`--measure-via capture`**. Never for control. |

Both natural wrong guesses are wrong:

- **USB cannot replace the LAN.** Measurement telemetry and every preset
  recall are network operations. A USB cable alone measures nothing.
- **USB is a poor substitute for the analog cable.** Feeding a stimulus over
  USB means repointing every preset's input block away from Inst 1 — invasive,
  and it defeats `--source input`, whose gate reads the instrument-input meter.

#### RUN FIRST. Do not ask anything before the dry-run.

**The dry-run is free, writes nothing, and answers every question you were
about to ask.** Cable connected? Stimulus reaching the jack? Rig calibrated?
Target reachable? All four are in its output. Asking the user instead is
guesswork dressed as diligence, and it has sent people back to hand-playing
six windows three separate times.

So the FIRST action on any level-matching request is:

```bash
helixgen device normalize <preset.hsp> --target-db <target>
```

Then react to what it actually said:

| What the run says | What you do |
|---|---|
| Trims, per snapshot | Show them. Offer `--yes`. Done |
| "measured nothing — pin the OUTPUT DEVICE" | NOW mention the cable: analog out → Inst 1, guitar unplugged, output device pinned |
| "far hotter/quieter than an instrument-level source" | The playback level is wrong, not the tone — every trim in that run is an artifact of it. Say so and run `device calibrate`; do NOT act on the trims |
| "was calibrated against …" (drift >3 dB) | Something in the playback path changed since calibration — this run is not comparable to earlier ones. Re-calibrate before trusting it |
| "this rig is not calibrated" | Mention it ONCE, AFTER the trims, as a footnote — the trims are still valid within the preset. Offer `device calibrate`; do not gate anything on it |
| "cannot replay the stimulus" | No `sox`. Say `brew install sox`, and that this run measured your playing instead |
| "UNREACHABLE (ceiling …)" | Gain staging, not levels — the `tone` skill's territory |

**Never present a menu of measurement modes.** Not "how do you want to feed
the signal", not "cable or play?", not "calibrate first?". The configured
mode is already in preferences, the engine ships a stimulus, and anything
missing announces itself. A question before the first run is a bug in how you
are using this skill.

#### Which mode — don't ask; `sample` already works

**Since core 0.39.0 the stimulus ships INSIDE the engine**
(`helixgen/assets/helix-cal-loop.wav`) and `sample` is the DEFAULT mode, so a
user who has configured nothing still gets an unattended run. **Do not open a
mode conversation.** Just normalize: the verb plays the loop itself, and if it
cannot (no `sox`, missing asset) it says so and measures the user's playing
instead — no run is ever blocked on this choice.

Raise modes only when the user brings them up, or when the run itself reports
it could not replay the stimulus. The table below is for those cases.

#### The modes, for when it does come up

The measurement is always the same; what varies is the **stimulus**. The
configured mode lives in `normalization.mode` in `~/.helixgen/preferences.json`
and `device normalize` reads it, so this is a once-per-rig decision, not a
per-run one.

| Mode | Stimulus | Physically needs | Cost |
|---|---|---|---|
| **`play`** (fallback) | the user plays the guitar | LAN only | ~10 s of steady playing per target — 31 tones is ~5 minutes of playing (longer in wall clock, with the loads between targets), and consistency across that span is on the human |
| **`sample`** (default) | a recorded loop from the computer into Inst 1 | LAN + analog cable + `sox` | one calibration (`device calibrate`), then unattended: **`device normalize` plays the stimulus itself** (0.35.0), one pass around each window. `--no-stimulus` opts out |
| **`looper`** | an on-device looper block replaying a recorded riff | LAN only | recording the loop first; implies `--source loop` (`gain_db` is null — compare `output_db`) |

**`sample` is the default and needs no setup** — the engine carries the
stimulus. What the user still has to do physically is cable their computer's
analog output into Inst 1; without it the loop plays into nothing and the run
reports "measured nothing — pin the OUTPUT DEVICE". That is a thing to fix
when it happens, not a question to ask up front.

`play` costs ~10 s of steady playing per target on EVERY run, forever (two
3-snapshot tones is six windows; a 31-tone library is minutes of continuous
playing each time). It is the fallback for a machine with no player binary —
never the recommended path.

#### First run — no `normalization` block yet

1. Read `~/.helixgen/preferences.json`. No `normalization` block is FINE —
   mode defaults to `sample`, the stimulus resolves to the packaged one, and
   the target to 17.5. Nothing needs writing before a first run.
2. Just run the normalize dry-run. If the stimulus reaches the jack you are
   done deciding anything.
3. Only if the run reports it measured nothing: say what to cable (analog out
   → Inst 1, guitar unplugged, and pin the computer's output device — the
   Stadium steals the system default).
4. **If the run says the rig is not calibrated** (core 0.40.0 prints this
   note), relay it plainly ONCE and offer to fix it — don't bury it and don't
   repeat it every run. What to say: the trims are still correct *within*
   each preset, but hitting the absolute 17.5 target and comparing runs made
   on different days both depend on the playback level, and
   `helixgen device calibrate` pins it for one window of playing, once per
   rig. If they decline, proceed — an uncalibrated run is useful, not
   broken.

**Calibration is a USER action, driven from here.** "calibrate my rig",
"the loop level is off", "set up the sample" — run `helixgen device
calibrate` and walk them through its two steps. Never send someone to
hand-edit `preferences.json`; the verb writes it, and the file is theirs
(local to their machine, never shared).
4. **Use the shipped absolute target, 17.5 dB** — the `setup` skill writes
   it into `normalization.target_db` with its provenance (no CLI verb does;
   the file is hand-managed). A profile without it makes every run
   self-anchor, which level-matches within one scope and leaves separate
   runs unmatched. It comes from exactly one measurement: the factory *Stadium
   Rock Rig* read a total of **17.51 dB** ([MEASURED] 2026-07-29, Stadium XL;
   factory presets all carry output level 0.0 dB, so total == chain gain).
   It is that one reference rounded — **not** an average of anything.
   Separately, four category representatives were measured to test whether
   per-category targets were worth having (German Lead 19.17, Modern Metal
   17.77, Quiet Time 15.54, Jazzy Jazz 9.21) and the answer was **no**:
   lead-over-rhythm is only 1.4 dB and the two cleans disagree by 6.3 dB, so
   no defensible per-category offset exists from that sample. One absolute
   target, reused everywhere. Corroboration: an already-normalized library
   tone measured 17.69 against a +17.9 output level.
5. Keep `target_source` alongside it, so a later session can tell a measured
   target from a guess.

#### `device calibrate` — the source-level calibration (0.35.0)

**Only `sample` and `looper` need this**; `play` mode's stimulus is the guitar.

```bash
helixgen device calibrate --stimulus <loop.wav> --guitar <slug>      # first time
helixgen device calibrate                                            # re-run from prefs
```

Why it exists: a **clean** chain tracks source level ~**1:1** while a
**saturated** one is nearly source-independent ([MEASURED] 2026-07-29,
model/firmware not recorded: **0.16 dB/dB** on a real high-gain preset — input
rose 36.6 dB, output moved 6). So the clean-to-saturated spread, and every trim
derived from it, is a function of how hard the source drives the chain — **not
a property of the preset**. Pick a playback level arbitrarily and the run is
perfectly repeatable and consistently wrong (error ≈ 0.84 × the level error).

What the verb does, so you can narrate it:

1. Asks the user to **play by hand** for one window and records the jack level
   `input_db` as the reference.
2. Plays the stimulus and steps the system output volume until it reads within
   `--tolerance-db` (default 1.0) of that reference. On macOS it sets the
   volume itself via `osascript`; elsewhere it reports the value to set by hand
   and stops.
3. Writes `normalization.mode = "sample"` (a profile already set to `looper`
   is PRESERVED — it needs the same calibration, and demoting it would flip
   the implied `--source` back to `input`), `normalization.sample` (path,
   volume, playback command) and `normalization.calibration` (reference and
   achieved `input_db`, the guitar, the date) into `preferences.json`,
   merging key-by-key so nothing else in the file is disturbed.
4. **Restores the output volume it found** on every exit path, success or
   failure — the loop drives the system volume, and a machine left at
   whatever the search reached, with a loop cabled into an amp, is not an
   acceptable exit state.

Two profile keys are **recorded but not acted on**: `sample.loop_seconds`
(documentation of the loop's length, for the whole-cycle rule below) and
`sample.output_device` (echoed back at you during calibration — helixgen
cannot select an output device, which is exactly why that step is a human
instruction). Don't tell a user that setting `output_device` fixes the
stolen-default problem; only changing it in the OS does.

**It nulls against `input_db`, never `gain_db`** — `gain_db` on a clean chain
is precisely the quantity that does *not* move with source level, so nulling
against it "converges" instantly at any arbitrary level and calibrates nothing.
**The reference guitar is recorded** because instruments differ by 10+ dB
(active EMG vs P-90); calibrating with a different guitar is a legitimate
reason to re-run, and `normalize` warns when the recorded guitar isn't the
user's `default_guitar`, or when the calibration is over 90 days old.

**A run that does not converge writes NOTHING.** The usual cause is the most
likely first-run failure of the whole procedure: the Stadium is itself a USB
audio interface and often **steals the system default output**, so the stimulus
leaves over USB, nothing reaches the jack, and the window reports "not enough
playing" with no hint why. Pin the computer's output device to the one cabled
to the jack before blaming anything else.

Session result for reference: an ESP LTD EC-1000 (active EMG) read `input_db`
−31.0; macOS output volume **53** produced −30.72 — 0.28 dB off, one iteration.


`device measure` (read-only) reduces playing-gated telemetry to robust dB
stats while the player plays — the input-invariant **chain gain** is the
number to compare across snapshots/presets (input-invariant for a **clean**
chain; saturation breaks it, which is why a replayed source has to be
level-calibrated — [MEASURED 2026-07-27, model/firmware not recorded: four runs
of one preset spread ~9 dB on source level alone; see "Calibrating a repeatable
source" below]). `device normalize` is the closed loop built on it: it recalls each target (each NAMED snapshot of a local
`.hsp`, or each tone of a manifest setlist), prompts the player to play per
target, and computes the dB trim that equalizes each target's **total
loudness** against the anchor — the first target that measured ok — or an
absolute `--target-db`. The measured chain gain **IS** the total: the meter
taps sit DOWNSTREAM of the output block's gain, so `gain_db` already contains
whatever output level is in force ([MEASURED] Stadium XL fw 1.3.2,
2026-07-30 — same preset and stimulus, only the output gain moved: `0 dB →
gain_db +8.37`, `−20 dB → gain_db −11.11`, a −20 dB write moving the meter
−20.04 dB; `docs/helix-protocol.md` §meter grids). Sizing each trim against
an **absolute** target is what makes re-runs converge (in-band zero trims, no
compounding).

> **Provenance tags.** Every meter-semantics claim in this section is tagged
> **[MEASURED …]** (naming the experiment, model and firmware) or
> **[INFERRED]**. An inference presented as a measurement is what broke
> `device normalize`: the old docs asserted the taps were *upstream* of the
> output gain, `normalize` added the output level on top of a `gain_db` that
> already included it, every trim was double-counted, and the loop oscillated
> instead of converging (core PR #51, hc-daz — fixed in core 0.33.0, and the
> engine this plugin pins is past it). Do not add an untagged claim here.

The essentials:

- **Every setting falls back to the profile (0.35.0).** `--target-db`,
  `--seconds`, `--tolerance-db`, `--source`, `--measure-via` and
  `--capture-input` resolve as **flag > `normalization` prefs block > the
  option's own default**. `--json` reports `settings_from`, naming each
  setting's origin (`flag` / `prefs` / `default`) — read it back rather than
  guessing what a run actually used. `normalization.mode: looper` implies
  `--source loop`, and a `sample`/`looper` run warns about a stale
  calibration before it starts measuring.
- **The reachability preflight tells you which tones are NOT a level problem
  (0.35.0).** A trim is the last stage of the chain, so a target can only be
  lifted to `measured total − the output level in force + 20` (the schema
  cap). Every measured target carries `ceiling_db` and `reachable` in
  `--json`, and anything the target overshoots is reported before the write.
  Those tones need **in-chain gain staging** — see "When a tone can't reach
  the target" below. **Their trim is NOT written** (0.37.0): clamping it at
  the cap would raise that chain's output, and its noise floor, by the same
  ~40 dB without reaching the target. The reachable targets of the same run
  still trim normally, and the plan marks the skipped ones UNREACHABLE with
  their ceiling — never "in band", which would read as already-correct.
- **DRY-RUN by default — always run and show the dry-run report first.**
  Measuring happens either way, but without `--yes` trims are only reported.
  Treat `--yes` as a separate, deliberate step after the user has seen the
  proposed trims.
- **`--yes` writes the LOCAL `.hsp` file(s) only — never the device copy.**
  Trims land as output-block `level` moves in the local source of truth:
  per-snapshot overrides in snapshot scope, a whole-preset uniform shift
  (base + any per-snapshot array, preserving the preset's internal balance)
  in setlist scope. **The device follows on the next `device copy`** — a
  normalize run without a follow-up copy changes nothing audible on the
  hardware.
- **Snapshot scope requires the ACTIVE device tone to BE that preset** —
  copy it and leave it active first. The active preset's name is
  verified before anything is measured; a mismatch aborts (an unverifiable
  name only warns). Setlist scope loads each tone by its observed CID and
  verifies the name — a mismatch means a stale observation and that tone is
  SKIPPED.
- **Skipped targets** (too little playing, no local `.hsp`, no matching
  device preset, name mismatch) get a warning and the run **exits 1** to flag
  the partial result — re-run for the stragglers; already-written files
  re-measure in band.
- **`--source loop` (0.27.0) — measuring off a front-of-chain looper.** When
  a looper replays a recorded signal instead of live playing, the input-jack
  gate reads pure silence (no pitch, no input level — every sample would gate
  out; [MEASURED — the observed run failure that motivated `--source loop` in
  0.27.0, model/firmware not recorded]), so loop mode gates on **chain-out
  level** instead. With no input reference, `gain_db` comes back `null` — the
  number to compare across
  targets is the raw **`output_db`** (the looped source is identical across
  targets by construction, so output-level differences ARE the chain
  differences). Works on both `measure` and `normalize`; keep the SAME loop
  replaying across every target of a run. Convergence is unchanged — trims are
  sized against an absolute target either way, and a re-measure reads the
  trimmed level.
- **`--measure-via capture` (0.35.0) — LUFS instead of the meter proxy.**
  Each target is recorded off the Stadium's **USB audio output** with `sox`
  and reduced to **BS.1770 integrated LUFS** rather than read off the
  telemetry meters. USB is downstream of the output gain too ([MEASURED]
  Stadium XL fw 1.3.2: output gain 8/14/20/25 dB gave captured RMS
  −30.20/−24.20/−18.20/−13.20 dBFS), so the same math and the same
  convergence hold. It needs `pip install 'helixgen[analyze]'` **and** the
  `sox` binary **and** `--capture-input NAME` — all three checked BEFORE the
  first capture, so a missing dependency never costs a played window.
  `--capture-input` is deliberately not defaulted: naming the device
  (`'Helix Stadium XL'`) never touches the system default input, and
  capturing the wrong input writes confident, wrong trims. Analysis runs over
  the MIDDLE of the window (`--capture-skip`, default 2.5 s off each end), so
  `--seconds` must exceed twice the skip — 30 s is the proven window.
  `--capture-dir` keeps each WAV for A/B listening or `analyze-audio`.
  **Whether LUFS level-matches better BY EAR than the meter median is still
  open** (hc-3kg — needs a listening test), so the default metric is
  unchanged. Offer it when the user cares about perceived loudness across
  very different gain structures, not by default.
- **An unreachable device fails fast (0.27.0).** `measure` — like `device
  tuner`/`device meters` — preflights reachability with one cheap TCP probe
  of the `--port` control port before streaming (the `--port` flag is
  honored now): a powered-off/unreachable device errors immediately instead
  of streaming silence for the whole window and ending in "no meter data".
- **Re-measuring IS a valid way to confirm a trim** — once the trim has been
  **copied to the device**. The taps sit downstream of the output-block gain
  ([MEASURED], above), so a landed trim moves `gain_db` by the written amount.
  What a re-measure cannot see is a trim that only exists in the local `.hsp`:
  `--yes` writes the file, `device copy` puts it on the hardware. (Earlier revisions of this skill said the opposite — "invisible by
  design, trust the dB math". That was wrong, and it is why nobody caught the
  double-counted trims.)
- It holds the `editbuffer` lock even in dry-run (it recalls snapshots /
  loads presets while measuring), and it changes the device's ACTIVE tone
  selection during the run (restored best-effort afterwards).
- **`--yes` also records the run on the tone's library metadata (0.26.0).**
  When the written `.hsp` is a registered tone-library variant, the run is
  written onto that variant as a `normalized` record carrying the full
  per-target measurement telemetry (exactly what this verb's `--json`
  reports — `gain_db`, `output_db`, `total_db`, `trim_db`, `applied`, …;
  the verb's `--json` lists the recorded variants under `library_recorded`).
  Human summaries surface in `helixgen describe <tone>` and
  `helixgen library show <name>`; the full telemetry is under
  `helixgen library show <name> --json`. Latest run wins (records
  overwrite); in-band zero-trim runs still record (they confirm the tone
  measures level-matched); dry-runs and non-library `.hsp` files never
  touch metadata. Note: a snapshot-scope `--yes` run with ANY skipped
  target records NO library metadata even though the ok targets' trims
  ARE written to the `.hsp` — re-run cleanly to get the record.

#### Running normalize well — field-proven guidance (live hardware, 2026-07-16)

How to brief the player and pick the flags; all of this is validated on real
hardware:

- **One riff, played steadily, through the whole run.** The player plays the
  SAME riff at the same intensity for the entire run; each target is
  measured for roughly one window, the snapshot recalls / preset loads
  between windows happen automatically, and the preset's prior state is
  restored when the run ends. The player's only job is to keep playing.
- **`--seconds 10` is the default** (lowered from 20 in core 0.33.0 — field
  use showed a 10 s window carries >2x margin over the playing gate: the gate
  needs ~4 s of credited playing). The
  gate needs **pitched, steady playing** (roughly 4 s of credited playing per
  window minimum); muted scratching, noodling pauses, or silence don't credit
  it.
- **Cross-tone level matching: ALWAYS pass an explicit absolute
  `--target-db`.** The default anchor (the first target that measures ok)
  equalizes **within that scope only** — separate runs won't land on a
  common level — and on snapshot scope the anchor can drag the whole preset
  down to its quietest snapshot's level. Pick one absolute target and reuse
  it on every preset/setlist that should sit level with the others.
- **A clean chain caps the reachable target.** The output-block `level` is
  capped at **+20 dB** by helixgen's own recipe schema (`recipe-reference.md`:
  `level` is −120..20), so a target above `chain gain + 20` is unreachable
  through the normal authoring path — e.g. a clean snapshot measuring −13 dB
  chain gain tops out at a total of ≈ +7. **This is a LOCAL SCHEMA limit, not
  a hardware one** ([MEASURED] Stadium XL fw 1.3.2, 2026-07-29: a `set-param`
  write of `25` was accepted, read back as `25.0`, and the hardware applied a
  faithful +5.00 dB over the +20 setting — capture peak −0.59 dBFS, so not a
  clipping artifact; see he-b9i. `device set-param` refuses an out-of-range
  value unless `--force` — the device itself still clamps nothing). Treat +20 as the ceiling to design
  against, not as a physical wall. Pick the target at or below the **quietest
  chain's ceiling** (the dry-run report shows every target's measured gain —
  read it before choosing `--target-db`).
- **Chain-out `output_db` over 0 dBFS in the results = in-chain clipping
  that normalize CANNOT fix** — the clipping happens **inside the chain**,
  upstream of the output block the trim moves, so the distortion is already
  baked into the signal before any level move touches it. (Trimming the output
  level *does* pull the reading down — the taps are downstream of it — which is
  exactly why chasing the number with level moves hides the problem instead of
  fixing it.) Flag it to the user as a **gain-staging problem inside the
  chain** (amp/drive levels — the `tone` skill's territory), then normalize
  again once the chain is clean.
- **Re-runs converge** (absolute-target math + the tolerance dead-band):
  each trim is sized to put the target AT `--target-db`, not to nudge it by a
  delta, and the next run measures the tone at its new level — so an in-band
  target gets a zero trim and **nothing compounds**. Re-running with a
  different `--target-db` is safe. [MEASURED] Stadium XL fw 1.3.2, 2026-07-30:
  a held-out control tone measured 28.46 dB, was trimmed −10.90 against a 17.5
  target, and after sync measured 17.78 — 0.28 dB off, one pass, no
  oscillation.

#### When a tone can't reach the target — escalate to gain staging

The reachability preflight names these; this is what to do about them. Found
on **3 of 31 tones** in a real library, so expect them.

The fix is **in-chain gain staging**, normally the amp's channel volume — and
`ChVol` is wildly non-linear in dB, so the moves are dramatic ([MEASURED]
2026-07-29, Stadium XL):

| Tone | Change | Chain gain |
|---|---|---|
| Warm Jazz Clean | `ChVol` 0.55 → 1.0 | **−26.01 → −1.32** (+24.7 dB) |
| Tool – Schism | both amps' `ChVol` raised | **−15.62 → +1.69** (+17.3 dB) |
| Tom Petty | `ChVol` 0.63 → 0.70 | **−2.56 → +13.25** (+15.8 dB) |

- **Raise `ChVol`, not the output cap.** The hardware does honor a write above
  +20 (he-b9i), but boosting a quiet chain ~40 dB at the *output* amplifies its
  noise floor by the same amount. Raising the amp's channel volume produces
  real signal instead.
- **On a dual-amp preset raise BOTH amps together**, or the blend moves.
- Hand it to the `tone` skill (that's its territory — amp/drive levels), then
  re-run `normalize`.

#### What `device calibrate` automates — and the parts still on you

`device calibrate` (above) runs the level-nulling procedure and persists it.
These facts still shape how you set the rig up and how much the numbers can be
trusted.

- **SOURCE LEVEL DETERMINES THE SPREAD — calibrate it, never just pick one.**
  A **clean** chain tracks source level roughly **1:1**; a **saturated** one is
  nearly input-independent. So the clean-to-saturated spread — and every trim
  normalize derives from it — is a function of **how hard the source drives the
  chain**, not a property of the preset. [MEASURED 2026-07-27, model/firmware
  not recorded]: four runs of one preset spread ~9 dB from source level alone.
  An arbitrary source level
  yields a perfectly repeatable rig producing trims that are an **artifact of
  that arbitrary choice**.
  **`device calibrate` does exactly this** — reference by hand, then null the
  stimulus against it — so reach for the verb rather than driving the two
  measurements yourself. The manual equivalent: measure with the player playing
  **by hand** and note `input_db`; then adjust the playback volume until the
  loop reads within **~1 dB** of it. `input_db` is the jack level itself, so
  it is chain-independent and works on any preset ([INFERRED] from the cell's
  position ahead of the chain — the tap-position experiment above was run on
  the chain-out cells, not this one, so treat "input_db is pre-chain" as
  unverified until someone applies a known delta around it) — whereas
  `gain_db` on a clean chain is precisely the quantity that *doesn't* move with source level, so
  nulling against it "converges" instantly at any arbitrary level. Record the
  setting; it is part of the rig, and changing it invalidates comparison with
  earlier runs. For that by-hand reference, pin the input impedance to a fixed
  value rather than Auto — a real pickup is impedance-loaded, so `FirstBlock`
  auto-modes make the reference itself preset-dependent.
  **Not loop-specific:** `--source input` and `--source loop` share the physics.
  This is also what reconciles "chain gain is input-invariant" above: that holds
  for a **clean** chain; saturation is what breaks it.
- **Play it gaplessly — `afplay` in a shell loop is not.** Each `afplay`
  invocation costs ~0.8–0.9 s of process startup, so `while :; do afplay …; done`
  turns a 5.00 s loop into a ~5.9 s period jittering ±0.3 s, destroying the whole
  point of an exact-length loop. Use sox's own `repeat`, which is gapless inside
  one effects chain:

  ```bash
  play -q helix-cal-loop.wav repeat 9999    # sox; ^C to stop
  ```

  Since 0.35.0 you do **not** run this yourself at all: both `device
  calibrate` and `device normalize` own the playback
  (`helixgen.device.stimulus`), starting the loop around each measurement
  window and stopping it on every exit path — including when the window
  raises. A `sample` profile with no `sample.path` is a usage error rather
  than a silent measurement of nothing, and a shell-looped `afplay` is
  refused outright. Drive playback yourself only with `--no-stimulus`.

- **Measure whole loop cycles.** For a periodic stimulus, a window of exactly
  *k* cycles covers the same set of signal values regardless of where it starts,
  so the reading stops depending on window phase. Set `--seconds` to a multiple
  of the loop length, or record a loop that divides the window. A 5.00 s loop
  suits both `--seconds 10` and the default `--seconds 20`.
  Scope it honestly: this matters most for `--source loop`'s raw `output_db` and
  for saturated chains. `gain_db` on a clean chain is largely phase-insensitive,
  and the residual error is a dB or two, not a wild number.
  Known ceiling: the meters are a ~10 Hz point sampler ([MEASURED] — the
  observed 2001 meter-frame rate; see `docs/helix-protocol.md`), and a loop
  whose period is an exact multiple of 0.1 s samples the *same* phase positions every cycle,
  so extra cycles don't dither that error away. A deliberately incommensurate
  period (5.03 s) would average better at the cost of the whole-cycle property.
  5.00 s takes the whole-cycle side of that trade.

**A ready-made stimulus** ships with the plugin at
`${CLAUDE_PLUGIN_ROOT}/docs/superpowers/specs/assets/helix-cal-loop.wav` —
copied to `~/.helixgen/stimulus/` on setup, because the plugin path carries a
version that changes under you — 10 guitar-DI notes E2–C5,
exactly 5.00 s (240000 samples at 48 kHz), peak −3 dBFS, CC0, rebuildable via
`build-helix-cal-loop.sh` beside it.

**Rig it like this.** Play into the **1/4" instrument jack** with the guitar
unplugged, and use the default `--source input`.

- **Pin the Mac's output device to the headphone jack.** The Stadium is itself a
  USB audio interface, so plugging it in often steals the system default output —
  the loop then leaves over USB, nothing reaches the jack, and `measure` reports
  "not enough playing" with no hint why. Most likely first-run failure.
- **Start the volume low with the input `Pad` engaged.** A headphone output is
  ~1–2 Vrms into an input expecting ~100 mV. The `output_db > 0` clipping
  guidance above catches chain-out clipping, *not* a slammed input converter.
- **Why the instrument jack specifically:** `--source input` credits a sample
  only when it sees **both** a real pitch reading and a non-silent
  instrument-input meter. A return/aux/USB feed is not expected to register on
  that meter — inferred from the input-source vocabulary, not documented, so
  treat it as the reason to start at the jack rather than a proven prohibition.
- **If the gate never credits the loop**, fall back to `--source loop`, which
  gates on chain-out level instead; `gain_db` then comes back null and
  `output_db` is the number to compare.

> **Heads-up before you re-copy normalized tones.** `device copy` overwrites the
> device preset's content with what's in the local `.hsp`. If the user has been
> editing that tone **on the hardware** and those edits were never pulled back
> (`device to-hsp`), the copy discards them. Ask before re-copying tones the user
> may have tweaked on the amp. Unlike the old sync, this only ever affects the
> tones you explicitly name.

**Manual per-snapshot counterpart.** Hand-balancing without the closed loop
is the local edit verb, not a device verb: `helixgen set-param <preset.hsp>
output level --snapshot <name-or-index> -- -3` (0.23.0; `--snapshot` also
works on library-block params and on `enable`/`disable`). Same rule applies:
it edits the local `.hsp`; the device follows on the next sync/install. Once
a param carries per-snapshot overrides, a later plain base edit of it is
inaudible on-device (`set-param` warns) — keep editing per-snapshot.

### Git-commit local artifact changes

Most of this skill only talks to the device, but two paths write **local**
files: registering an IR to fix an `errors[]`/`irs[]` unregistered-IR entry
(changes `mapping.json` in the IR library) and `device to-hsp` writing a
tone's `.hsp` back into the library. When either happens,
commit the changed file(s) if the containing directory is git-managed:

1. **Detect per-directory** — `git -C <dir> rev-parse --is-inside-work-tree`
   on the specific directory that changed (IR library or preset output dir),
   not whatever repo you happen to be running in. Skip silently if it errors
   or prints `false`.
2. **Honor `git_commit_tones`** from `preferences.json` (`"auto"`/`"true"`/
   `"false"` — same vocabulary as the `tone`/`setup` skills; default `"auto"`
   commits whenever step 1 says yes).
3. **Respect `guard_paid_irs_in_git`** — never force-add a gitignored paid IR
   `.wav`; commit `mapping.json` only.
4. **Stage exactly the changed path(s)** — `git -C <dir> add -- <changed
   files>`, never `-A`/`.`. Check `git -C <dir> status` first: if the repo
   already has unrelated staged changes, warn the user and skip.
5. **Commit locally, never push** — `git -C <dir> commit -m "<message>"` with
   a short message, e.g. `ir: register missing IR for White Limo Lead sync`
   or `device: refresh restored tone <name>.hsp`.

Keep every git command scoped with `-C <dir>` (as in step 1) — your shell's
cwd is usually **not** the directory that changed, so an unscoped
`git add`/`commit` targets the wrong repo.

This is separate from the device verbs themselves, which only ever touch the
device — it applies just to these two local-write side paths.

## Workflow

### 1. Copy the tones on

```bash
helixgen device copy <tone.hsp> --to <setlist> --json
```

One call per tone. No membership step, no registration, no manifest. If the
setlist isn't on the device yet, `helixgen device setlist create <name>` first
(the error names it).

A single call locks itself. For a longer session — several tones, plus IR
housekeeping — take a session lease first (`device lock --scope library --scope
irs --label "<what>" --ttl 900`), carry the printed `HELIXGEN_LOCK_TOKEN` on
every verb, and release with a token-prefixed `device unlock`.

**Order:** `--pos N` places the reference; omitting it appends. An **occupied**
position is **refused**, not inserted — stacking two references at one position
is uncataloged device behavior (#69). To place into an occupied spot, copy it
(appending), then `device move <name> --in <setlist> --to N`.

### 2. Read each result

Each call returns `{ok, action, name, cid, pool_cid, posi, setlist, irs, errors}`.
`action` is `"created"` or `"updated"` — that's your confirmation the upsert did
what you expected. `ok` reports the **preset** write; a failed IR shows in
`errors[]` without failing the copy (the cab will be silent until you fix it).

Fixes, by failure — see "Why a copy fails" above for the full list:

- **`could not resolve helixgen model 'X'`** — not installable as-is; report it.
- **ambiguous name** — pass `--cid` from the listed candidates, or rename one.
- **unregistered IR** — `register-irs` the WAV, then re-copy (see **Git-commit
  local artifact changes**).
- **dropped connection** — re-run the same call; reboot the Helix if it persists.

### 3. IRs — usually automatic

`device copy` uploads each tone's referenced IRs first (instant registration
under the tone's exact hash), so **you normally do nothing**. Two caveats:

- An IR that isn't in your local `mapping.json` can't be resolved — it appears in
  the result's `irs[]` and the cab will be silent. Register it first
  (`helixgen register-irs`) or import it in HX Edit, then re-copy.
- `--no-irs` skips IR upload entirely — only when the IRs are known to be on the
  device already and you want a faster call.
- **2048-IR cap** (firmware 1.4; checked from core 0.55.0). The device holds at
  most 2048 Cab IRs. A copy whose missing IRs would go past that refuses the
  whole IR batch before uploading (`ir_cap` in the result, naming how many
  still fit); `push-ir` and backup restore refuse the same way. Free space with
  `device ir-prune` (dry run first) or `delete-ir`, then re-copy.
- **Firmware 1.4: IR transfer needs a one-time key capture** (hgc-6r5.11). The
  1.4 editor stopped bundling the `hedit` SFTP key and rotated it, so until the
  new key is on this machine any IR the device lacks fails with `SFTP connect to
  hedit@<ip> failed: Authentication failed.` (IRs already on the device still
  resolve by hash, and `list-irs` works — it's OSC, not SFTP.) **Fix (macOS):
  run `helixgen device link-key` once** (hgc-6r5.15). It re-signs a debuggable
  copy of your installed Stadium app, attaches, and — while you import one new IR
  in the app's Cab IR browser — captures the key to `~/.helixgen/id_hedit`, where
  the engine (≥0.56.0) finds it automatically. It needs the `linkkey` extra, so
  install it alongside device first:

  ```bash
  uv tool install --force 'helixgen[device,linkkey]==0.110.0'
  helixgen device link-key          # follow the printed prompt; import one IR
  ```

  Then `copy` / `push-ir` / `pull-ir` / `backup` work normally. The key stays on
  this machine — it is never uploaded, committed, or shared. If `link-key` can't
  attach (non-macOS, or a locked-down app), fall back to the manual
  `tools/resign-debug-app.sh` + `tools/frida_sftp_auth.py` in helixgen-core, or
  just import the WAVs in the Stadium app's Cab IR browser and re-run `device
  copy`. This is a credential setup step, not a network flake — don't retry or
  reboot to "fix" it.

### 4. Photograph the device

`device backup` reads **every** preset off the device, so it is not free — back
up only when it buys recoverability the library's own git history doesn't:

- **Before a destructive device op** — `rm`, `restore` (above all `--prune`),
  `delete-ir`, or `ir-prune --yes`. The pre-op photograph is the only undo for
  bytes you're about to overwrite or delete on the hardware.
- **Once, at the end of a multi-tone session** — to record the final device
  state as a readable diff.

**Do not back up after a routine single-tone push.** A tone copied from the
tracked library is already in `~/.helixgen` git history, so re-photographing the
whole device adds nothing and just re-reads every preset. Same for "offer a
backup every round" — one photograph per session, not one per change. (A tone
pushed from an **ad-hoc path outside the library** isn't in that history —
there, the recoverable copy is the source `.hsp`, so keep it rather than reach
for a device backup.)

```bash
helixgen device backup --dry-run     # what drifted since the last photograph?
helixgen device backup               # write it
git -C ~/.helixgen diff              # read the change (textconv renders .sbe)
git -C ~/.helixgen add -A backup && git -C ~/.helixgen commit -m "device: <what>"
```

Both **running** and **committing** the backup are the user's call, not
automatic — offer, don't assume (the pre-destructive-op backup is the one you
may just take). This is also how you answer "what changed on my Helix?":
`backup --dry-run` against live, or `git log`/`git diff` against history.

### 5. Restore

```bash
helixgen device restore --dry-run                 # always first
helixgen device restore [--from <git-ref>] [--setlist <name>]
```

For a wiped device, a bad experiment, or "put it back the way it was Tuesday"
(`--from HEAD~3`). Additive-and-update by default.

> **`--prune` deletes device presets absent from the snapshot.** Show the user
> the `--dry-run` plan and get explicit confirmation first. No undo.

To recover a preset the user edited **on the amp**, don't restore — pull it into
the library: `helixgen device to-hsp <CID> -o <name>.hsp`. See "The other
direction" for what survives.

### 6. Report back

Tightly:
1. **What's on the device now** — the setlist and its tones in order
   (`device setlist list`).
2. **What you changed** — created vs updated, per tone.
3. **What errored and the fix** — each failure with its remedy.
4. **IRs** — uploaded vs any that couldn't be resolved (so the user registers
   them).
5. **Whether it's backed up** — for a destructive op or the end of a multi-tone
   session, offer to back up / commit. After a single-tone push from the tracked
   library, say it's in the library git history and skip the device backup (for
   a push from an ad-hoc path, point at the source `.hsp` instead).

## Failure playbook — the exact errors

| Error / symptom | What it means | Do |
|---|---|---|
| `SFTP connect to hedit@<ip> failed: Authentication failed.` | Stadium firmware 1.4 rotated the `hedit` key and no longer bundles it (hgc-6r5.11) | run `helixgen device link-key` once (macOS; IR section), or import the IR in the Stadium app; then re-copy. Not a network flake |
| a device verb fails fast with an error naming `device discover` (no `--ip`, no `$HELIXGEN_HELIX_IP`, no persisted record) | no device address is known — there is **no built-in default IP** (0.24.0); this is an immediate instructive failure, never a stall | run `helixgen device discover` once (persists the record); if it finds nothing, ask the user for the IP and pass `--ip` |
| device verbs time out / can't connect at the recorded address after working before | the persisted discover record went stale (new network or DHCP lease) | re-run `helixgen device discover`, then retry the verb |
| a verb exits non-zero rejecting an **empty/whitespace-only `--ip`** | `--ip ""` (usually an unset shell var that expanded to nothing) is a mistake, not a request to fall back (behavior change, #77) | omit `--ip` to fall back to the persisted record, or pass a real address |
| setlist not found on device (`create it with \`helixgen device setlist create ...\``) | the named setlist isn't on the device yet | run `device setlist create <name>`, then re-sync |
| `could not resolve helixgen model 'X'` | a block model doesn't bridge to the device | that tone isn't installable as-is; report it |
| cab silent / "No Model" after sync | referenced IR not in local `mapping.json` | `helixgen register-irs` the WAV, then re-sync (or import in HX Edit) |
| sync fails partway / device stops responding | the Stadium's flaky network stack dropped the connection | **re-run** the same sync (idempotent); if it persists, **reboot the Helix**, then re-run |
| `device setlist add` raises a name-collision error | the tone's `meta.name` is already registered to a **different** `.hsp` file (unique-name rule) — NOT triggered by adding the same tone to another setlist | rename one tone, or point at the already-registered file |
| `helixgen: command not found` / `ModuleNotFoundError` traceback | the CLI isn't provisioned, or a stale install shadows the uv tool on PATH | run the `setup` skill's step 0 (`uv tool install 'helixgen[device]==0.110.0'`), or invoke `"$(NO_COLOR=1 uv tool dir --bin)/helixgen"` (or `~/.local/bin/helixgen`) by absolute path |
| a mutating verb waits ~30 s then exits non-zero naming a lock **holder** (label / pid / host / age) | another helixgen process or agent on this machine holds that scope's advisory lease | wait and retry, or coordinate with whatever the label names — do **NOT** reach for `--no-lock` (see **Device locks** above) |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Parsing `.hsp` files (`json.loads`, magic-strip) to classify tones | Never parse `.hsp` bytes — just copy them; the per-call result tells you what failed |
| `view`-ing every tone / listing factory presets **before** copying | Copy first — each call reports its own failure. Analysis up front is wasted work |
| Looking for a "template" or checking factory-preset "coverage" | There are no templates — a copy is a faithful, template-free transcode |
| Reaching for a whole-library sync | There isn't one. `device copy <tone.hsp> --to <setlist>` per tone — it upserts and uploads IRs in one call |
| Looking for `device add` / `unsync` / `setlist add` / `helixgen register` to "register" a tone first | All retired. There is nothing to register — copy the file |
| Reading or migrating `~/.helixgen/setlists/manifest.json` | It's dead. If one exists, the migration is `device backup` → commit → delete it |
| Hand-editing `~/.helixgen/backup/<serial>/setlists/*.json` to change the device | That's a photograph, not a control surface. Use `device move` / `device rm` |
| Telling the user to create a setlist in the Stadium app | Not needed any more — `device setlist create <name>` creates it on the device (#8 shipped) |
| Guessing which preset a duplicate name means | Ambiguity is a hard error listing the competing cids — pass `--cid`, or rename one. Never guess |
| Passing `--pos N` at an occupied position and expecting an insert | It's refused (#69) — copy (appending), then `device move <name> --in <setlist> --to N` |
| Assuming `device copy` leaves a cab silent unless you ask for IRs | IRs upload **by default** — `--no-irs` is the opt-out (the reverse of the retired `install --auto-irs`) |
| Running `device restore --prune` without showing the plan | `--prune` deletes device presets absent from the snapshot and has no undo — always `--dry-run` and confirm first |
| Re-copying a tone the user has been editing on the amp | The copy overwrites the device preset with the local `.hsp`. Pull the hardware edits back first (`device to-hsp`), or ask |
| Passing `--no-lock` because a verb reported a lock holder | The holder message means another agent/process is mid-write on the device — wait/retry or coordinate; `--no-lock` is only ever used on the user's explicit direction |
| Running a long multi-verb device flow (full sync session, bulk IR housekeeping) without a session lease | `device lock --scope <s> --label "<what you're doing>" --ttl <covers the flow>`, carry the printed `HELIXGEN_LOCK_TOKEN` on every verb, `device unlock` at the end |
| Holding a session lease past the end of the flow (letting it expire on its own) | A token-prefixed `HELIXGEN_LOCK_TOKEN=<token> helixgen device unlock` releases it immediately — run it when the flow ends, including on failure paths (bare `device unlock` from a fresh shell can't prove ownership and keeps the lease) |
| Reading helixgen **source** to confirm behavior or guard against "version drift" | Don't source-dive. The engine is the uv-tool-installed helixgen-core package, **not** any checkout in the working directory — so reading cwd source can *mislead* about the actual version. Per-verb `--help`, `device setlist list`, the call's result dict, and `docs/CLI.md` are the authoritative contract (see "Where the answers live" above) |
| Diagnosing a dropped connection as a coverage failure | It's the flaky network stack — re-run the same call, reboot the Helix if it persists |
| Hunting for the device's IP by hand (router UI, arp scans) or assuming a default address exists | Run `helixgen device discover` once — it persists the record and every verb resolves it; there is no built-in default IP (0.24.0), and a missing address fails fast pointing at discover |
| Treating `device normalize` as a device write, or skipping the copy after `--yes` | Normalize writes trims into the **local `.hsp` only** — the device preset is untouched until the next `device copy`; and it's dry-run by default — show the user the dry-run report before `--yes` |
| Re-measuring to confirm a trim **before copying it** | `--yes` writes the local `.hsp` only, so the hardware is still at the old level and the re-measure reads "no change" — copy first, *then* re-measure (the taps ARE downstream of the output gain, so a landed trim moves `gain_db` by the written amount) |
| Level-matching across presets/setlists with the default anchor (no `--target-db`) | The anchor equalizes within one scope only, and on snapshot scope can drag a preset to its quietest snapshot's level — always pass one explicit absolute `--target-db` and reuse it across runs (see the field-proven guidance above) |
| Trying to fix a target whose chain-out `output_db` is over 0 dBFS with normalize | The clipping happened inside the chain, upstream of the output block the trim moves — a level trim pulls the reading down without undoing the distortion; fix the chain's gain staging (amp/drive levels, `tone` skill), then re-run |
| Calibrating in `sample` mode and never checking which output device the audio leaves by | The Stadium is itself a USB interface and steals the system default output — the stimulus never reaches the jack and every window reports "not enough playing". It is the most likely first-run failure; pin the output device before debugging anything else |
| Running a `sample`-mode normalize on someone else's calibration (different guitar, moved knob, new cable) | The trims become an artifact of the wrong source level — instruments differ by 10+ dB. `normalize` warns; re-run `device calibrate` rather than dismissing it |
| Chasing an unreachable target with more level | The preflight already said it: `measured + 20` is the ceiling, and above it the fix is the amp's `ChVol`, not the output block (raising the output ~40 dB raises the noise floor with it) |
| Measuring a looper-replayed signal with the default input gate | The input jack is silent while a front-of-chain looper replays, so the default gate credits nothing and the window fails — pass `--source loop` (and compare raw `output_db`, not `gain_db`, across targets) |
| Reaching for a `--force` to overwrite an occupied setlist position | There isn't one — an occupied named-setlist position is refused (#69, the error identifies the incumbent by cid). `device rm <name> --from <setlist>` the incumbent first, or copy and `device move` |
