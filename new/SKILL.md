---
name: new
title: Create a Pixelorama document
description: Create a new Pixelorama project with the right canvas size, palette and layer structure, so later work does not have to fight the setup. Use when starting fresh rather than editing an existing sprite.
---

# Create a Pixelorama document

Set-up mistakes are expensive to undo: a canvas that is the wrong size means
redrawing, and a palette chosen after the art means repainting. Get these four
things right and the rest of the work is drawing.

Pixelorama has no indexed colour mode. Every project is RGBA, and a palette is
a reference rather than a hard drawing constraint. Palette compliance is
enforced by `validate_sprite` and repaired by `remap_to_palette`, not by the
document format.

## Procedure

1. **Connect.** `list_canvases`. If it fails, stop and tell the user to open
   Pixelorama and enable the PixMcpBridge extension. There is no headless
   fallback.

2. **Read what is already open.** `describe_canvas` and `get_layers`. An
   existing project's size, palette and layer names usually answer half of the
   setup questions.

3. **Create the canvas.**

   ```text
   create_canvas(width: 32, height: 32, name: "knight")
   ```

   - Size to the game's grid if there is one: a 16×16 tile game wants character
     sprites that are a multiple of 16 in at least one dimension.
   - Leave headroom. A 32×32 canvas for a 28px-tall character gives room for a
     weapon raise or a jump squash without a later canvas resize.
   - `create_canvas` opens a new tab; it does not overwrite the current one.

4. **Set the palette before drawing.**

   ```text
   suggest_palette(theme: "PICO-8")
   create_palette(name: "knight", colors: ["#000000", "#1d2b53", "…"])
   switch_palette(name: "knight")
   ```

   Or build a palette from ramps:

   ```text
   generate_color_ramp(base_color: "#c04030")
   add_palette_color(colors: ["#e88a7a", "#c04030", "#7a2430"])
   ```

   See [rules/01-palette-and-color.md](../rules/01-palette-and-color.md).

5. **Build the layer structure** in one `batch_commands` call, so it is one
   undo step:

   ```json
   {
     "operations": [
       { "tool": "add_layer", "params": { "name": "sketch" } },
       { "tool": "add_layer", "params": { "name": "base" } },
       { "tool": "add_layer", "params": { "name": "shading" } },
       { "tool": "add_layer", "params": { "name": "outline" } }
     ]
   }
   ```

   Layers are added bottom-to-top: the first created is the bottom layer. For
   anything that will be animated, build the full character rig instead — see
   `pixelorama:rig`. Splitting baked pixels apart later is real work.

   `create_layer_group` can make a folder, but the MCP has no tool to move an
   existing layer into it. For rigs, use flat, uniquely named layers.

6. **Save immediately**, so the user has a file and undo has an anchor:

   ```text
   save_project(path: "…/knight.pxo")
   ```

   Ask where, or put it beside whatever project the user is working in. A
   Pixelorama project is `.pxo`, not `.aseprite`.

7. **Confirm** what you made in one line: size, palette, layer names. Mention
   that Pixelorama does not lock drawing to the palette and that
   `validate_sprite` will check compliance later.

## Then

`pixelorama:draw` to block in the art.

## Related

[Rules: palette and colour](../rules/01-palette-and-color.md),
[layers and rigging](../rules/06-layers-and-rigging.md),
and the tool guide in [compatibility guide](../README.md#pixelorama-mcp-compatibility-guide).
