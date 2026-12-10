# Tone default preferences + pre-run plan banner — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Capture the two remaining tone-request preamble items as `preferences.json` keys and show a standardized "Tone plan" banner before each generation, so the owner stops retyping venue/research/setlist boilerplate.

**Architecture:** Documentation-only change to three skill docs (`setup`, `tone`, `device`), pinned by one content-check test. No code, no CLI, no engine change. Two new flat prefs keys (`always_research_fresh`, `default_setlist`) resolved by the same `named → pref → fallback` idiom already used for `default_venue`, learned via the setup skill's confirm-first-then-silent write-back.

**Tech Stack:** Markdown skill docs; `pytest` content checks in `tests/test_skills.py` (no new deps — stdlib `re`/`pathlib` as the file already uses).

**Spec:** `docs/superpowers/specs/2026-12-06-tone-default-prefs-design.md`

## Global Constraints

- Plugin-skills-only change — no companion helixgen-core PR, no new `helixgen` CLI surface (`device copy --to <setlist>` and `--venue` already exist).
- Keys are flat in `~/.helixgen/preferences.json`, matching `default_guitar` / `default_venue` style.
- Resolution idiom per key: `named by user → pref value → unset fallback`; never ask on a routine request.
- Device install stays an explicit offer, never automatic (ask-first device rule).
- Banner wording for the `always_research_fresh` and `default_setlist` lines, the key names, and the source-tag convention are copied verbatim from the spec's banner block.

## Review Focus

- **`default_setlist` set but the user names a setlist inline** — the inline name must win over the pref (tagged `(you)`), not be silently overridden by the default. Pinned in Task 2's test (banner source-tag precedence documented).
- **Both new keys unset (first run / fresh profile)** — the banner must still print with fallback lines, and nothing must start asking venue/research/setlist questions it didn't ask before. Pinned in Task 2's test (fallback-line text documented).
- **`default_setlist` set but device offline / copy declined** — the post-authoring copy is an offer; declining or an unreachable device must leave the authored `.hsp` in the library intact and not error the tone flow. Pinned in Task 2's doc text ("offer once, yes/no; library save already done").

---

### Task 1: Preferences keys owned + scaffolded by the setup skill

**Files:**
- Modify: `skills/setup/SKILL.md` — the "Keys this skill owns" line (~294) and the Converge "Ask, because you cannot know" list (~270–285) and the step-0.5 scaffold note (~220–245).
- Test: `tests/test_skills.py`

**Interfaces:**
- Produces: two documented keys — `always_research_fresh` (bool) and `default_setlist` (string) — that Task 2 reads from in the tone and device skills. Resolution + write-back semantics are the setup skill's existing confirm-first-then-silent rule.

- [ ] **Step 1: Write the failing test** — add to `tests/test_skills.py`:

```python
def test_setup_skill_owns_tone_default_prefs() -> None:
    text = (SKILLS_ROOT / "setup" / "SKILL.md").read_text()
    assert "always_research_fresh" in text
    assert "default_setlist" in text
    # listed among the keys this skill owns, not just mentioned in passing
    assert "Keys this skill owns" in text
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 -m pytest tests/test_skills.py::test_setup_skill_owns_tone_default_prefs -v`
Expected: FAIL (`always_research_fresh` / `default_setlist` absent).

- [ ] **Step 3: Add the keys to the setup skill**

In `skills/setup/SKILL.md`:
- Append `always_research_fresh` and `default_setlist` to the "Keys this skill owns" list.
- Add both to the Converge "Ask, because you cannot know" list, each one line: `always_research_fresh` — whether the owner always wants a fresh, researched build over adapting an existing tone; `default_setlist` — which setlist new tones land in on the Helix. Note they follow the same confirm-first-then-silent write-back and that unset means "no default" (don't guess).
- In the step-0.5 scaffold list, state both seed unset on a fresh `preferences.json`.

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 -m pytest tests/test_skills.py::test_setup_skill_owns_tone_default_prefs -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add skills/setup/SKILL.md tests/test_skills.py
git commit -m "feat(setup): own always_research_fresh + default_setlist prefs keys"
```

---

### Task 2: Tone plan banner, research-fresh handling, and setlist copy offer

**Files:**
- Modify: `skills/tone/SKILL.md` — step 1/1b research (~123–140); a new banner subsection at the end of step 1 (before 1b runs); the post-authoring close (step 7 area) and the "touches the device in exactly two places" note (~18).
- Modify: `skills/device/SKILL.md` — the `device copy … --to <setlist>` section (~348, ~648) to read `default_setlist` as the `--to` default when none is named.
- Test: `tests/test_skills.py`

**Interfaces:**
- Consumes: the two keys documented in Task 1.
- Produces: no downstream consumers (leaf behavior).

- [ ] **Step 1: Write the failing test** — add to `tests/test_skills.py`:

```python
def test_tone_skill_documents_plan_banner_and_research_fresh() -> None:
    text = (SKILLS_ROOT / "tone" / "SKILL.md").read_text()
    assert "Tone plan" in text              # the banner header
    assert "always_research_fresh" in text  # research-fresh handling
    assert "default_setlist" in text        # post-authoring copy offer
    # banner documents its source-tag convention (inline name beats pref)
    assert "(you)" in text

def test_device_skill_defaults_copy_to_default_setlist() -> None:
    text = (SKILLS_ROOT / "device" / "SKILL.md").read_text()
    assert "default_setlist" in text
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 -m pytest tests/test_skills.py::test_tone_skill_documents_plan_banner_and_research_fresh tests/test_skills.py::test_device_skill_defaults_copy_to_default_setlist -v`
Expected: FAIL (strings absent).

- [ ] **Step 3: Edit the tone skill**

In `skills/tone/SKILL.md`:
- Step 1b: add that when `always_research_fresh` is true, do the 1b research without shortcutting and never offer to reuse/adapt an existing library tone; unset → unchanged.
- Add a banner subsection (e.g. "### 1c. Show the tone plan — always") instructing: print the banner immediately after step-1 inputs resolve and before the 1b research / step-2 sketch. Paste the spec's banner block verbatim, including the source-tag convention (`(you)` / `(<key>)` / `(first run)`) and the unset-fallback lines. State it's informational and does not block.
- At the post-authoring close: if `default_setlist` is set, offer once (yes/no) to `device copy <hsp> --to <default_setlist>`; the library save is already done, so a decline or offline device leaves the `.hsp` intact.
- Update the "touches the device in exactly two places" note to three (all offered, none automatic).

- [ ] **Step 4: Edit the device skill**

In `skills/device/SKILL.md` `device copy` section: when the user asks to copy without naming a setlist and `default_setlist` is set, use it as the `--to` default (an inline-named setlist still wins).

- [ ] **Step 5: Run the full suite to verify green**

Run: `python3 -m pytest tests/ -q`
Expected: PASS (new tests green, nothing else broken — especially the existing setup/tone/device content checks and frontmatter size limits).

- [ ] **Step 6: Commit**

```bash
git add skills/tone/SKILL.md skills/device/SKILL.md tests/test_skills.py
git commit -m "feat(tone): pre-run Tone plan banner + research-fresh + default_setlist copy offer"
```

---

### Task 3: Release bump

**Files:**
- Modify: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (versions must match).

**Interfaces:** none.

- [ ] **Step 1: Pick the next free version** — re-fetch `origin/main`, read current version in both files, bump patch/minor per the change (new skill behavior → minor).

- [ ] **Step 2: Bump both files to the same version.**

- [ ] **Step 3: Run the suite once more** — `python3 -m pytest tests/ -q` → PASS.

- [ ] **Step 4: Commit**

```bash
git add .claude-plugin/plugin.json .claude-plugin/marketplace.json
git commit -m "release X.Y.0 — tone default prefs (always_research_fresh, default_setlist) + pre-run banner"
```

(No engine pin bump — this change adds no CLI surface. The merge to `main` triggers the release workflow per CLAUDE.md.)
