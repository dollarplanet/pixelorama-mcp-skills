# Pixelorama skill pack

Agent workflows for drawing pixel art in **Pixelorama** through the installed
Pixelorama MCP server. This is a Pixelorama adaptation of
[`with-pebbly/aseprite-ai-artist`](https://github.com/with-pebbly/aseprite-ai-artist);
the original craft rules are vendored under `rules/`.

Each skill is a procedure, not a description. They are ordered so mistakes are
caught while they are still cheap.

## Requirements

- Pixelorama open, with the PixMcpBridge extension enabled.
- The `pixelorama` MCP server configured in your agent (already installed in
  this workspace).
- No headless mode: every action happens in the connected Pixelorama window.

Check the connection with `list_canvases` before starting. If it fails, stop
and fix the bridge — do not edit files on disk as a fallback.

## Skills

| Skill | Use when |
|-------|----------|
| `pixelorama:studio` | Any request — picks, orders and runs the others; the default entry point |
| `pixelorama:brief` | The request is open-ended and needs decisions before drawing |
| `pixelorama:concept` | Anything new: art spec → image-model prompt for a concept sheet or storyboard → import it as a reference |
| `pixelorama:new` | Starting a fresh `.pxo` document |
| `pixelorama:palette` | Choosing, building or repairing colours |
| `pixelorama:draw` | The main drawing work |
| `pixelorama:shade` | Flat art needs volume |
| `pixelorama:rig` | A character needs to be animatable |
| `pixelorama:animate` | Building a cycle |
| `pixelorama:tileset` | Level art and anything that repeats |
| `pixelorama:review` | Before saying anything is finished |
| `pixelorama:fix` | Editing art that already exists |
| `pixelorama:export` | Handing files to a game engine |

`submit` is intentionally absent: the Aseprite gallery contract requires
`.aseprite` sources and an Aseprite plugin version, so it cannot accept a
Pixelorama project. Save the `.pxo` and export the files instead.

## Read this before the first tool call

`PIXELORAMA-MCP.md` is the authoritative tool guide: connection check, 0-based
indices, `.pxo` paths, palette semantics, the grid → `draw_pixels_fast` recipe,
preview/readback/diff/compare recipes, validation, export, and the list of
features the MCP does not provide.

The short version:

- **0-based** frames, layers and tags.
- **`.pxo`**, not `.aseprite`.
- Palettes are references, not locks; run `remap_to_palette` and
  `validate_sprite`.
- Most draw tools do not honour a selection mask; scope by layer and exact
  coordinates.
- One `batch_commands` or `draw_pixels_fast` call is one undo step.
- `capture_canvas_image` is how you look at the result. A tool result saying
  pixels changed is not evidence the sprite is right.

## Layout

```
README.md              this file
PIXELORAMA-MCP.md      tool guide and compatibility recipes
NOTICE.md              upstream attribution (MIT)
LICENSE                MIT licence text
rules/                 62 craft rules, adapted and vendored
brief/SKILL.md
concept/SKILL.md
new/SKILL.md
palette/SKILL.md
draw/SKILL.md
shade/SKILL.md
rig/SKILL.md
animate/SKILL.md
tileset/SKILL.md
review/SKILL.md
fix/SKILL.md
export/SKILL.md
studio/SKILL.md
```

Skills reference `rules/` rather than restating craft, so a rule has exactly
one place to be wrong. Tool references use the Pixelorama MCP names; if your
client prefixes them, use the prefixed form it shows.
