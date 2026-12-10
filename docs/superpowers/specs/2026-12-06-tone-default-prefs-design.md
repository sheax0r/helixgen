# Tone default preferences + pre-run plan banner — design

**Status:** approved 2026-12-06

## Intent / why

Starting a new tone, the owner restates the same preamble every time: venue
(headphones), "research from scratch / ignore any similar tone we already
have," and the target setlist. Venue and guitar are already preferences
(`default_venue`, `default_guitar`) that the tone skill resolves silently.
Capture the remaining two the same way so the preamble stops being typed, and
print a standardized banner of the resolved inputs before generation so a
wrong default is caught before it spends a whole generate cycle.

The owner's own framing: "this is just another form of [the prefs we already
save]." Correct — the mechanism already exists (`~/.helixgen/preferences.json`
with the setup skill's *confirm-first-then-silent* write-back). This adds two
keys to it and a display step; it invents nothing.

## Goals

- Two new flat keys in `preferences.json`, captured via the existing
  confirm-first-then-silent pattern (first time it's set from what the user
  says, offer to save; silent on every run after).
- The tone skill resolves every input silently from prefs — no extra questions
  on a routine request.
- A fixed **Tone plan** banner printed after step-1 resolution and before the
  step-1b research / step-2 sketch, each line tagged with where its value came
  from.

## Non-goals

- No HTML/clickable widget.
- No mining of past guitar-training transcripts for defaults.
- No new `helixgen` CLI or engine surface — this is a plugin-skills-only change
  (no companion helixgen-core PR). `device copy --to <setlist>` already exists;
  `--venue` already exists.

## Anti-goals

- Don't make tone generation ask *more* questions.
- Don't auto-write to the device. Installing a preset stays an explicit offer,
  per the ask-first device rule the skills already follow.

## Constraints

- Flat keys, matching the existing `preferences.json` shape
  (`default_guitar`, `default_venue`, `favor_irs`, …).
- Resolution idiom identical to venue: `named by user → pref → unset fallback`,
  and "never ask on a routine request."
- Device copy stays an *offer*, never automatic.

## Approaches considered

1. **Prefs keys + silent resolution + pre-run banner — chosen.** Smallest
   change, reuses the house pattern, no new surface.
2. **Standalone pre-filled HTML form.** Rejected: extra machinery and a
   copy/paste step, and it doesn't match how guitar/venue already work.
3. **Mine ~90 transcripts to seed defaults.** Rejected: expensive and fragile;
   capture-first-use reaches the same place for free.

## The design

### New preference keys (`~/.helixgen/preferences.json`)

- `always_research_fresh` (bool) — always author a new tone from reference
  research; never pause to suggest adapting an existing library tone.
  *Honest scope:* thin code effect. The tone skill already *requires* research
  for artist/song/gear targets (step 1b) and never auto-reuses a library tone
  today, so this key mainly codifies a standing "don't second-guess me with
  'you already have something similar'." It is a behavioral default, not a
  toggle over an existing branch.
- `default_setlist` (string) — the setlist used as `device copy --to` when the
  tone is put on the Helix.

Both are owned/documented by the **setup** skill (added to its "Keys this skill
owns" list and its Converge "Ask, because you cannot know" list), scaffolded
absent (unset, no guess), and learned via confirm-first-then-silent.

### Tone skill behavior

- **Research:** at step 1/1b, when `always_research_fresh` is true, do the step
  1b research without shortcutting and do not offer to reuse/adapt an existing
  library tone. Unset → current behavior unchanged.
- **Banner:** after step-1 inputs are resolved (guitar, venue, role(s),
  research mode, setlist) and *before* the step-1b research or step-2 sketch,
  print the Tone plan banner (format below).
- **Post-authoring copy offer:** after the tone is saved to the library, if
  `default_setlist` is set, *offer* once to copy it there
  (`device copy <hsp> --to <default_setlist>`), yes/no. This is a third
  offered device-touch point; update the skill's "touches the device in exactly
  two places" note to three (all offered, none automatic).

### Device skill behavior

- When the user asks to copy a tone to the Helix without naming a setlist and
  `default_setlist` is set, use it as the `--to` default.

### The Tone plan banner

```
── Tone plan ──────────────────────────────────
  Request:   lead in White Limo by Foo Fighters   (you)
  Guitar:    ibanez-prestige                       (default_guitar)
  Venue:     headphones                            (default_venue)
  Research:  fresh build, no reuse                 (always_research_fresh)
  Setlist:   Gigs — will offer to copy after save  (default_setlist)
────────────────────────────────────────────────
Generating now — say so to change any line.
```

- Source tag per line: `(you)` = named inline this request; `(<key>)` = from
  prefs; `(first run)` = captured this run (unset before).
- An unset key shows a sensible fallback line, never blank — e.g.
  `Venue: (none set) — behaving as before`,
  `Setlist: (none set) — saving to library only`.
- The banner is informational; it does not block. The user redirects by
  replying, consistent with "silent."

## Left to the builder

- Exact box-drawing characters / column widths of the banner.
- Exact placement anchor of the banner subsection within step 1.
- A content-check test in `tests/test_skills.py` asserting the two keys and the
  banner are documented in the right skills.
