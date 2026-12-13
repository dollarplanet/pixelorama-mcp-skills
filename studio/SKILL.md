---
name: studio
title: Take any Pixelorama request end to end
description: The front door for any Pixelorama or pixel-art request. Works out what the user actually wants, picks which workflows to run and in what order, hands parts to specialist subagents where the harness has them, and does not stop until the result has been looked at and reviewed. Use when a request spans several steps ("make me an animated knight for Godot") or when you are unsure which workflow applies.
---

# Take any Pixelorama request end to end

The other workflows each do one thing well. This one decides which of them the
request needs, runs them in the order that keeps mistakes cheap, and owns the
result until it is finished. It does not replace them: at every step, read the
workflow it names and follow that — do not do the step from memory.

## Procedure

1. **Connect and check the bridge.** Call `list_canvases`. If it fails, stop and tell
   the user what to fix: Pixelorama must be open, the PixMcpBridge extension
   enabled, and the MCP server reachable. There is no headless fallback, and
   editing files on disk instead is never an acceptable recovery. Also call
   `get_canvas_info` and `list_palettes` so you know what is open.

2. **Read the room.** `describe_canvas`, `get_layers`, `get_frames`,
   `get_animation_tags` on whatever is open. An open project changes the plan:
   "make it bigger" means a sprite that exists, and its canvas and palette
   answer questions you would otherwise have to ask.

3. **Classify the request** against the table below. Most requests are one row;
   a big one ("animated knight, export for Godot") chains several. Write the
   chain down before starting — it is the plan you report progress against.

4. **Decide once whether to ask.** Open-ended requests start with
   `pixelorama:brief`, which puts every decision to the user in one message.
   Specific requests ("add a 1px outline", "export this as a GIF") do not — just
   do them. Never ask more than once per stage: a user who asked for a whole
   animation does not want to approve every frame.

5. **Design before drawing.** Anything new — a character, a prop, a scene, an
   animation — goes through `pixelorama:concept` before a pixel is placed: it
   writes the art spec (scenario, palette, poses), turns it into a prompt for
   an image model, and offers the user two ways on: generate a concept sheet or
   storyboard with that prompt and send it back, or continue without one. That
   offer rides in the brief's message when there is a brief, so the user still
   answers once. If they will send references, stop and wait; when the images
   arrive, `pixelorama:concept` reads them into a PixelSpec and imports them. If
   the user already supplied reference art, skip the prompt and go straight to
   reading it.

6. **Run the chain.** For each stage, read its skill and follow it. Hand a
   stage to a specialist subagent when your harness has one — the agent reads
   the same rules, so the result is the same whether it runs or you do. Run
   agents one at a time: they all edit the same open project, and two at once
   will fight over the active layer and frame.

7. **Look after every stage that changed pixels.**
   `capture_canvas_image(scale: 1)` for the read, `get_region` when position
   matters, and a hidden reference layer + capture when there is a reference.
   A stage is done when you have seen its result, not when its tool reported
   success.

8. **Get judged by someone who did not draw it.** For anything you drew or
   changed, hand the result to a fresh critic subagent where the harness has
   one — never grade your own work in place of it; you know what you meant, so
   you see it. Give it the document name and the brief, nothing about how it
   was made. Elsewhere, run `pixelorama:review` and do its cold read first.
   Wait for the critic's answer in the foreground; do not set timers, wake-ups
   or polling loops for it.

   The critique decides whether you iterate at all. A draft ships as it is when
   its critique has **no BLOCKING finding and scores 7/10 or more** — note its
   other findings in your report and stop. Below that, or while any BLOCKING
   finding remains, fix it — at most three fix rounds. Stopping a weak draft
   only because nothing was marked BLOCKING leaves it weak.

   Each round fixes the BLOCKING findings, or when there are none the one
   change the critic names as its first fix — never a general polish. A fresh
   critic always finds something, and each finds something different; polishing
   on that alone rebuilds parts that already worked. The guards below are what
   keep a round from doing that:

   - **Snapshot before you touch it.** `save_project` the document, then
     `export_image` the current frame (or `export_gif` for an animation) to a
     scratch path. To keep a layer exact, `duplicate_layer` it, read
     `get_layers` to find the duplicate's stable ID, name the copy
     `snapshot-<layer>`, and hide it. Restoring means copying the snapshot's
     pixels back with `draw_pixels_fast`, or deleting the changed layer and
     `duplicate_layer`-ing the snapshot back into place.
   - **Fix, don't redraw.** A fix changes the pixels the finding points at —
     `get_region` that region, change those cells, write them back — or
     recolours a mass that is too dark (`color_replace` / `adjust_hsv`). If the
     round changed more than about a quarter of a layer's opaque pixels, it was
     a redraw: restore the snapshot and make the smaller fix. Never touch pixels
     the brief says must stay as they are.
   - **Decide by comparison, not by score.** Scores from separate critic calls
     are not on one scale. After the fix, export the new version next to the
     snapshot, and give **one** critic call both images, in an order it cannot
     read anything into (`a.png`, `b.png`, coin-flipped), asking which is the
     better sprite for the brief and whether the BLOCKING finding is gone. Keep
     the fix only if it picks the new one; otherwise restore. Two rounds in a
     row that the comparison rejects end the loop.

   If the three rounds run out while a BLOCKING finding remains or the last
   critique scored under 7/10, do not stop silently: report the finding that is
   still standing and ask the user whether to run more rounds. In a run with no
   one to ask, stop and say so in the report.

   Do not change pixels after the last critique; anything you edit afterwards
   goes back to the critic. A critique whose cold read did not name your subject
   is the most important finding you will get: the picture does not say what you
   think it says. Report each round: the BLOCKING finding, what you changed, and
   which version the comparison chose.

9. **Report** in a few lines: what exists now (document, layers, tags, files
   written), what you decided on the user's behalf, what you compromised on and
   why — including where the sprite departs from the reference on purpose. Show
   it — a `capture_canvas_image` or the exported file's path, not an adjective.

## Connection

This MCP has no live/headless split. It edits the Pixelorama instance the bridge
is attached to. That has three consequences:

- If `list_canvases` fails, the answer is to fix the connection, not to switch
  modes or edit files.
- Pixelorama may have several project tabs. `list_canvases` tells you which is
  active; `switch_canvas` changes it. Confirm the tab before drawing.
- The active layer and frame are shared state. Pass `layer` and `frame` on every
  drawing call instead of relying on whatever was active.

Say which project tab you worked in in the report.

## Routing

| The user wants | Chain |
|----------------|-------|
| Something new, loosely described ("a knight") | `pixelorama:brief` + `pixelorama:concept` (one message) → `pixelorama:new` → `pixelorama:palette` if the palette is not settled → `pixelorama:draw` → `pixelorama:shade` → `pixelorama:review` |
| Something new, fully specified | `pixelorama:concept` → `pixelorama:new` → `pixelorama:draw` → `pixelorama:shade` → `pixelorama:review` |
| Pixel art of a picture the user supplied ("make this character a sprite") | `pixelorama:brief` if size or palette is open → `pixelorama:concept` from its reference step → `pixelorama:new` → `pixelorama:draw` → `pixelorama:review` |
| An animation of a character | the drawing chain above if nothing exists yet, with a storyboard in the concept prompt → `pixelorama:rig` → `pixelorama:animate` → `pixelorama:review` |
| An animation of a sprite that is already rigged | `pixelorama:concept` for the storyboard (offer) → `pixelorama:animate` → `pixelorama:review` |
| Tiles, terrain, level art | `pixelorama:brief` if open-ended → `pixelorama:concept` (an environment sheet) → `pixelorama:tileset` → `pixelorama:review` |
| Colours changed, a retro look, a cleanup | `pixelorama:palette` → `pixelorama:review` |
| Volume, light, "it looks flat" | `pixelorama:shade` → `pixelorama:review` |
| A change to existing art ("make it more menacing", "fix the hands") | `pixelorama:fix` → `pixelorama:review` |
| An opinion ("is this good?", "why does it look off?") | `pixelorama:review` only — report, do not edit unless asked |
| Files for an engine or for sharing | `pixelorama:review` if not already done → `pixelorama:export` |
| Words on the art — a label, score, title card | `pixelorama:draw` (its Text section) → `pixelorama:review` |

If a request fits no row, it is usually a direct tool call ("rename the layer",
"add a frame"): make it, look if pixels changed, and say what you did.

## Subject rules

Before a stage draws or animates something, read the rule files for its
subject — every stage, and every agent you hand a stage to. Two or three files
is normal; reading all of them is not. Each one has size budgets, mistakes, a
review list and grid templates to transcribe with `draw_pixels_fast`.

| Drawing | Read |
|---------|------|
| Any character | [proportions by size](../rules/30-proportions-by-size.md), [anatomy and pose](../rules/31-anatomy-and-pose.md), [character design](../rules/36-character-design.md) |
| Its face, eyes, expression | [heads and faces](../rules/32-heads-and-faces.md), [eyes and expressions](../rules/33-eyes-and-expressions.md) |
| Hands, feet, a held weapon | [hands and feet](../rules/34-hands-and-feet.md) |
| Hair, clothing, armour, capes | [hair and clothing](../rules/35-hair-and-clothing.md), [soft materials](../rules/23-materials-soft.md) |
| A turnaround, top-down or 8-direction set | [views and directions](../rules/37-views-and-directions.md), [top-down animation](../rules/47-top-down-animation.md) |
| A dialogue portrait | [portraits](../rules/38-portraits.md) |
| Any animation | [timing and spacing](../rules/40-timing-and-spacing.md), plus the cycle below |
| Idle, walk/run, jump, attack | [idle and breathing](../rules/41-idle-and-breathing.md), [walk and run](../rules/42-walk-and-run.md), [jump, fall, land](../rules/43-jump-fall-land.md), [attacks and impacts](../rules/44-attacks-and-impacts.md) |
| Hair, capes, tails in motion; tiny movement | [secondary motion](../rules/45-secondary-motion.md), [subpixel animation](../rules/46-subpixel-animation.md) |
| Animals | [quadrupeds](../rules/50-quadrupeds.md), [animal gaits](../rules/51-animal-gaits.md), [birds and flight](../rules/52-birds-and-flight.md), [small creatures](../rules/53-small-creatures.md) |
| Monsters | [monster design](../rules/54-monster-design.md), [character design](../rules/36-character-design.md) |
| Sky, landscape, a background | [skies and atmosphere](../rules/60-skies-and-atmosphere.md), [landscapes and terrain](../rules/61-landscapes-and-terrain.md), [parallax backgrounds](../rules/62-parallax-backgrounds.md) |
| Trees, water, ground | [trees and foliage](../rules/63-trees-and-foliage.md), [water](../rules/64-water.md), [ground, rocks, grass](../rules/65-ground-rocks-grass.md) |
| Tilesets, buildings, rooms | [tiles and autotiling](../rules/66-tiles-and-autotiling.md), [architecture and interiors](../rules/67-architecture-and-interiors.md) |
| Anything with depth: perspective, isometric, solid forms | [perspective](../rules/70-perspective.md), [isometric](../rules/71-isometric.md), [3D forms](../rules/72-3d-forms.md) |
| Items, weapons, vehicles, rotating objects | [props and items](../rules/73-props-and-items.md), [vehicles and machines](../rules/74-vehicles-and-machines.md), [rotation and turnarounds](../rules/75-rotation-and-turnarounds.md) |
| Fire, smoke, magic, hits, particles, weather | [VFX: fire, smoke, magic](../rules/80-vfx-fire-smoke-magic.md), [impacts and game feel](../rules/81-impacts-and-game-feel.md), [particles and weather](../rules/82-particles-and-weather.md) |
| UI, icons, text | [UI and icons](../rules/83-ui-and-icons.md), [bitmap fonts](../rules/84-bitmap-fonts.md) |
| Colour, materials, light | [colour for pixel art](../rules/20-color-for-pixel-art.md), [hard materials](../rules/22-materials-hard.md), [soft materials](../rules/23-materials-soft.md), [lighting scenarios](../rules/24-lighting-scenarios.md) |
| A retro platform look or a fixed palette | [limited and platform palettes](../rules/21-limited-and-platform-palettes.md), [platform styles](../rules/90-platform-styles.md) |
| Line quality, AA, dithering, small sizes | [lines and curves](../rules/10-lines-and-curves.md), [clusters and noise](../rules/11-clusters-and-noise.md), [anti-aliasing](../rules/12-anti-aliasing.md), [dithering and texture](../rules/13-dithering-and-texture.md), [readability and scale](../rules/14-readability-and-scale.md) |
| A whole scene | [composition and scenes](../rules/91-composition-and-scenes.md) |
| Review, or "it looks AI-made" | [generated-art tells](../rules/92-generated-art-tells.md), [review checklist](../rules/07-review-checklist.md) |

## Specialists

If the harness ships specialist agents, use them for the stages they own;
elsewhere, run the matching skill yourself. This pack assumes no particular
agent names.

| Stage | Skill fallback |
|-------|----------------|
| Proposing and justifying a palette | `pixelorama:palette` |
| Planning and building the layer rig | `pixelorama:rig` |
| Key poses, timing and tags before frames are drawn — and storyboard panels | the planning half of `pixelorama:animate` |
| A scored, located critique; read-only | `pixelorama:review` |

Give an agent the brief, the PixelSpec if there is one, the document name and
the stage it owns — it starts with no memory of this conversation.

## What this workflow must not do

- **Skip the brief on an open-ended request** to seem fast. Guessed size and
  palette cost a full redraw when they are wrong.
- **Skip the concept offer on something new** because drawing straight away
  looks faster. The user decides whether to generate references; you decide
  only how to phrase the prompt.
- **Pixelize a reference** — downscale it onto the canvas and call it art. It is
  a guide for shapes and poses; the pixels are still drawn.
- **Ask about things a default covers.** Light from the upper-left is not worth
  a round trip.
- **Declare done without a look and a review.** A tool result saying pixels
  changed is not evidence the sprite is right.
- **Leave the user's document in a state they did not ask for** — stray scratch
  layers, a changed active frame, colours added to the palette without saying so.
- **Assume Aseprite semantics.** Indices are 0-based, files are `.pxo`, the
  palette does not lock drawing, and most draw tools ignore the selection mask.

## Related

`pixelorama:review` for what "finished" means, `README.md` (the compatibility guide) for tool
recipes and limitations, and [rules: core principles](../rules/00-core-principles.md)
for the craft every stage relies on.
