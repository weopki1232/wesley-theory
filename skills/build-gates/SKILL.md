---
name: build-gates
description: Gated build for anything the user judges by eye or that spans more than one session - VFX and spell effects, 3D models, animations, a visual look, a new skill or site. Use when the user asks to make, recreate or redo one of these, sends references / a kit / a model for one, or rejects a result ("still not it", "unusable", "again"). Brief, all references, a written "usable" test and a cheap look check each get the user's OK before the full build starts.
---

# Build gates

A **miss** = something built that the user can't use. A game's flame-stream effect missed five times
(Nov 2026) for four reasons, and each gate below closes one:

| Cause of the miss | Gate that catches it |
|---|---|
| Built before the inputs were real (a promised "pack" never existed; I wrote a stand-in) | 1 Inputs |
| "Done" meant a local-only demo, not a usable spell - 7 PASS tests, still unusable | 0 Brief, 2 Usable, 5 Accept |
| Meshes, melt, timings and tests built while the look was still unapproved | 3 Look |
| Rebuilt the same way after each rejection | Stop rule |
| Look built from the brief's WORDS after a /clear - no reference picture opened until after the user rejected it; the convenient texture beat the written spec (flame redo round 1, Nov 2026) | 1.5 Ref sheet, 3 steps 0 + 5 |

## How every gate runs

- A gate is passed when the user says OK to it. Write their answers and the OK into the brief file
  (`<project>\briefs\<thing>-<YYYY-MM-DD>.md`), so the next session starts from it, not from memory.
- One message per gate: all its questions together (`AskUserQuestion`, up to 4, recommended option
  first). Look up facts yourself; ask only what only the user knows.
- People react to concrete things, not abstract choices. Where a question is about looks, show options.
- Before gate 0, read the last 10 lines of `references/miss-log.md` - the same causes repeat.
- **Open what the user's EYES must judge - never just a path.** Ref sheets, comparison images, variant
  stills, clips, finished PDFs: open them for the user (`start <file>` on Windows, `open <file>` on macOS,
  `xdg-open` on Linux) in the same turn you ask about them, and again after every revision. **Text is not
  opened** (briefs, reports, notes): put what they must answer in the chat message itself.

## Gate 0 - Brief. Done when the brief names all seven:

1. What it is for: which spell / key / screen / feature it serves.
2. Who sees it: only the caster, or every player.
3. Real or demo: wired into the game, or a look test only (demo only if the user says so).
4. Where it is seen from: normal camera distance, close-up, UI size.
5. Budget: fps, triangle count, file size - whatever the platform limits.
6. What it replaces or must match (an existing effect, the user's model, a style).
7. Out of scope for this round.

Scope still fuzzy after that: run the `grill-me` interview before going on.

## Gate 1 - Inputs. Done when every input is on disk and each reference has a "use this part" line.

1. Ask for **all** references in one list: images, clips, the user's model/kit, anything promised ("the
   pack", "my other version"). Say what kind helps most (motion = a clip, not a still).
2. Check that each promised file exists, and hash every zip/model the user sends (two zips in the original
   project were byte-identical to earlier ones). Something missing: say so and wait. Building a stand-in for
   a missing input needs the user's explicit OK, written in the brief as a stand-in.
3. For each reference write one line: what to copy (colour / shape / motion / timing) and what to ignore.
   Flag mismatches with the target (the flame refs showed two casters clashing; we were building one).
4. A realistic or painterly look with no reference to work from: say so, and propose a source - a real
   asset, a bought plugin, a marketplace base, a public-domain original - before any hand-building.
5. **Ref sheet.** Words don't carry a look across a /clear. Build ONE labelled image of the key references
   (each cell = picture + its use-this-part line; PIL, ~9 cells) and save it as `<refs>\REF-SHEET.jpg`.
   Name its path at the top of the brief. Any later session working on the look opens it first.

## Gate 2 - Usable test. Done when 3-5 checks are in the brief and the user OKs them.

Each check is something the user can do in the real thing, e.g. "press Q in Play: flame leaves the staff
gem · the other player sees it · I like it at normal camera distance · 60 fps with two players casting".
These checks are what "done" means in gate 5. Unit tests and timings support them; they don't replace them.

## Gate 3 - Look. Done when the user picks one variant.

0. **Open the ref sheet (Read the image) before choosing any texture, colour or size.** Pick materials
   against the pictures and the use-this-part lines, not against what is already in the project.
1. Build 2-3 rough variants that differ in **one** variable. Label them A / B / C.
2. Use the cheapest form that shows the look: motion = a short video the user watches (Roblox Studio's MCP
   has `video_capture`; give them the path); a still look = an image. Only enough code to show it - no
   systems, wiring, tests or polish yet.
3. Show it from the gate-0 viewing distance.
4. **Self-check before the user sees it:** put your frames next to the ref sheet's (one comparison image)
   and measure what can be measured (hue split, screen share). A difference you can name = fix it or say it
   up front. Showing a variant you already know misses the refs wastes their round.
5. The user rejects all of them: add a line to the miss log, ask one question - what exactly is wrong
   (colour, shape, motion, size, speed) - and change only that in the next round. If they say it is wrong
   across the board, skip the one-variable round: diagnose (comparison image, each difference + its root
   cause + "fixable by tuning?"), cross out the methods the causes rule out, and apply the stop rule now.

**Stop rule:** after two rejected look rounds, change the method instead of iterating it again. Propose a
different source: a real asset, a bought tool or plugin, a marketplace base to learn from, the user's own
model, or compositing onto a real reference. An aura effect took 3 rounds until free marketplace auras
showed the technique (Nov 2026). A woodblock look took 7 hand-drawn rounds and then 30 minutes on a real
print (Aug 2026).

## Gate 4 - Build. Done when the picked look works in the real game path.

Build only the picked variant: wiring, multiplayer, performance, cleanup. The platform's own skill applies
(e.g. a Roblox Studio skill - backups, safe edits, tests). Keep the look exactly as approved. If a build
constraint forces a visible change, show the user before carrying on.

## Gate 5 - Accept. Done when every gate-2 check has PASS or FAIL with evidence and the user has tried it.

Report each check by name. Any FAIL = not done; say which. The user plays it, or watches the clip, and
says yes.

## Miss log

Whenever the user rejects or abandons a build, append one line to `references/miss-log.md`:
`date | thing | round | the gate that should have caught it | cause in the user's words`.

## When to skip the gates

A code fix, a number tweak, or a small change to a look the user already approved: build it directly.
