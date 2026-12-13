# Pixelorama skill pack

Agent workflows for drawing pixel art in **Pixelorama** through the installed
Pixelorama MCP server. This is a Pixelorama adaptation of
[`with-pebbly/aseprite-ai-artist`](https://github.com/with-pebbly/aseprite-ai-artist);
the original craft rules are vendored under `rules/`.

Each skill is a procedure, not a description. They are ordered so mistakes are
caught while they are still cheap.

## Contents

- [Requirements](#requirements)
- [Install](#install)
- [Skills](#skills)
- [Before the first tool call](#before-the-first-tool-call)
- [Pixelorama MCP compatibility guide](#pixelorama-mcp-compatibility-guide)
- [Layout](#layout)
- [Attribution](#attribution)
- [License](#license)

## Requirements

1. **Pixelorama** installed and running (1.1.10 or newer; 1.2+ is supported by
   Pixelorama-MCP), with the PixMcpBridge extension enabled.
2. **Pixelorama-MCP** installed and connected:
   <https://github.com/abidoo22/Pixelorama-MCP>. It provides the toolset these
   skills call.
3. **Node.js 18+** for the MCP server.
4. **An agent that supports Agent Skills** (`SKILL.md`) — OpenCode, Claude
   Code, Codex CLI, Gemini CLI, Cursor, Windsurf, GitHub Copilot, Cline, Amp,
   or another client using the same open format. Fallback instructions for
   agents without native support are in [Install](#install).
5. **Git** or a ZIP download of this skill pack.

There is no headless mode: every action happens in the connected Pixelorama
window. The skill pack calls `list_canvases` first; if that fails, stop and fix
the bridge — do not edit files on disk as a fallback.

## Install

Skill memakai standar **Agent Skills** (`SKILL.md`), jadi satu salinan folder
bisa dipakai oleh banyak agent. Tidak ada build step dan tidak ada package
manager: skill hanyalah folder berisi `SKILL.md` plus file pendukung.

Metode yang dipakai di sini adalah **copy ke folder skills project**.

### MCP dan skill itu dua hal terpisah

Skill mengatur **cara agent bekerja**; MCP menyediakan **tool Pixelorama** yang
dipanggil skill. Keduanya harus siap.

- Pixelorama harus terbuka.
- Extension PixMcpBridge harus aktif.
- MCP server `pixelorama` harus terdaftar dan tersambung di agent.
- Skill ini akan memanggil `list_canvases` lebih dulu; jika gagal, agent
  berhenti dan meminta koneksi diperbaiki.

Cara mendaftarkan MCP berbeda per agent. Ikuti README Pixelorama-MCP, lalu
sesuaikan dengan format config agent kamu. Contoh untuk OpenCode:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "pixelorama": {
        "type": "local",
        "command": [
          "node",
          "/path/ke/Pixelorama-MCP/mcp-server/dist/index.js"
        ],
        "protocol": "legacy"
      }
    }
  }
}
```

Contoh di atas hanya bentuk umum. Path, flag, dan opsi bisa berbeda tergantung
versi Pixelorama-MCP dan agent. Selalu cek dokumentasi agent untuk format MCP
yang benar.

### Struktur yang benar

Copy **isi** skill pack ke folder skills agent, bukan hanya satu atau dua
folder skill. Struktur akhirnya:

```text
<skills-dir>/
├── animate/SKILL.md
├── brief/SKILL.md
├── concept/SKILL.md
├── draw/SKILL.md
├── export/SKILL.md
├── fix/SKILL.md
├── new/SKILL.md
├── palette/SKILL.md
├── review/SKILL.md
├── rig/SKILL.md
├── shade/SKILL.md
├── studio/SKILL.md
├── tileset/SKILL.md
├── rules/
└── README.md
```

Kenapa harus begini:

- Setiap skill merujuk `../rules/` dan `../README.md` (panduan kompatibilitas).
  Kalau hanya folder `draw/` yang dicopy, link-nya putus.
- Sebagian agent hanya memindai satu level di bawah folder skills. Menaruh
  skill di dalam folder pembungkus tambahan bisa membuatnya tidak terdeteksi.
- Nama folder terakhir yang berisi `SKILL.md` menjadi ID skill: `studio`,
  `draw`, `review`, dan seterusnya.

### Copy ke project

#### Linux / macOS

Dari root project:

```bash
mkdir -p <skills-dir>

rsync -a \
  --exclude .git \
  --exclude LICENSE \
  /path/ke/pixelorama-skill-pack/ \
  <skills-dir>/
```

`<skills-dir>` diganti sesuai agent (lihat tabel di bawah). Contoh untuk
Claude Code:

```bash
mkdir -p .claude/skills
rsync -a --exclude .git --exclude LICENSE \
  /path/ke/pixelorama-skill-pack/ .claude/skills/
```

Alternatif tanpa `rsync`:

```bash
mkdir -p <skills-dir>
cp -R /path/ke/pixelorama-skill-pack/{animate,brief,concept,draw,export,fix,new,palette,review,rig,shade,studio,tileset,rules} <skills-dir>/
cp /path/ke/pixelorama-skill-pack/README.md <skills-dir>/
```

#### Windows PowerShell

Dari root project:

```powershell
$src = "C:\path\ke\pixelorama-skill-pack"
$dst = ".claude\skills"   # ganti sesuai agent

New-Item -ItemType Directory -Force $dst | Out-Null
Get-ChildItem $src -Force |
  Where-Object { $_.Name -notin @(".git", "LICENSE") } |
  Copy-Item -Destination $dst -Recurse -Force
```

### Folder skills per agent

| Agent | Project skills dir | Global/user dir | Invoke | Catatan |
|---|---|---|---|---|
| **OpenCode** | `.opencode/skills/` | `~/.config/opencode/skills/` | `@studio` atau minta biasa | Jalankan `/reload`; lihat <https://opencode.ai/docs/skills> |
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` | `/studio` | Mulai sesi baru jika skill belum muncul; lihat <https://code.claude.com/docs/en/skills> |
| **Codex CLI** | `.agents/skills/` | `~/.agents/skills/` | `$studio` atau `/skills` | `SKILL.md` wajib punya `name` dan `description`; lihat <https://learn.chatgpt.com/docs/build-skills> |
| **Gemini CLI** | `.agents/skills/` atau `.gemini/skills/` | `~/.gemini/skills/` | `/skills list`, `/skills reload` | Skill harus tepat satu level di bawah folder skills; workspace harus trusted |
| **Cursor** | `.cursor/skills/` atau `.agents/skills/` | `~/.cursor/skills/` | `/` lalu pilih skill | Juga membaca `.claude/skills/`; lihat <https://cursor.com/docs/skills> |
| **Windsurf** | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` | Cascade → Customizations → Skills | Juga membaca `.agents/skills/`; lihat <https://docs.windsurf.com/windsurf/cascade/skills> |
| **GitHub Copilot** | `.github/skills/` | `~/.copilot/skills/` | `/skills` | Mungkin perlu mengaktifkan `chat.useAgentSkills`; lihat docs VS Code/Copilot |
| **Cline** | `.cline/skills/` | `~/.cline/skills/` | `/` lalu pilih skill | Juga membaca `.claude/skills/` dan `.clinerules/skills/` |
| **Amp** | `.agents/skills/` | `~/.config/agents/skills/` atau `~/.agents/skills/` | Minta biasa; Amp memilih dari `description` | Lihat <https://ampcode.com/docs/customize/skills> |

Path dan nama perintah bisa berubah antar versi. Tabel ini ringkasan; dokumentasi
resmi agent tetap menjadi sumber utama.

### Verifikasi

Setelah copy, reload/restart agent sesuai kebiasaannya, lalu cek skill:

| Agent | Cek |
|---|---|
| OpenCode | `/reload`, lalu `@studio` |
| Claude Code | mulai sesi baru, lalu `/studio` |
| Codex CLI | `/skills`, lalu `$studio` |
| Gemini CLI | `/skills reload`, lalu `/skills list` |
| Cursor | restart Cursor, lalu ketik `/` dan cari `studio` |
| Windsurf | Cascade → Customizations → Skills |
| GitHub Copilot | `/skills` |
| Cline | ketik `/` lalu pilih skill |
| Amp | minta agent memakai skill; restart jika belum terlihat |

Uji koneksi Pixelorama dengan permintaan aman:

```text
pakai skill studio untuk mengecek canvas Pixelorama yang sedang terbuka
```

Agent seharusnya memanggil `list_canvases` dan melaporkan canvas yang terbuka.

### Cara memanggil skill

ID skill adalah nama folder:

- `studio` — pintu masuk untuk semua permintaan
- `brief` — merencanakan sprite sebelum menggambar
- `concept` — concept sheet / storyboard
- `new` — membuat dokumen `.pxo` baru
- `palette` — memilih dan memperbaiki palet
- `draw` — menggambar
- `shade` — shading
- `rig` — memisahkan layer untuk animasi
- `animate` — membuat cycle
- `tileset` — tileset
- `review` — review sebelum selesai
- `fix` — mengedit art yang sudah ada
- `export` — export ke game engine

Cara memanggilnya berbeda: `/studio` di Claude Code/Cursor, `$studio` di Codex,
`@studio` di OpenCode, atau minta biasa dan biarkan agent memilih berdasarkan
`description`.

### Update

Copy ulang dengan perintah yang sama, lalu reload/restart agent. `rsync` akan
menimpa file lama. Kalau memakai `cp`, hapus dulu folder skill lama agar tidak
tercampur.

### Uninstall

Hapus 13 folder skill, `rules/`, dan `README.md` dari folder skills agent.
Jangan hapus file lain di folder itu.

```bash
cd <skills-dir>
rm -rf animate brief concept draw export fix new palette review rig shade studio tileset rules README.md
```

Kalau folder skills itu juga dipakai project lain, jangan hapus `README.md`
sebelum memastikan itu memang README pack ini.

Ini tidak menghapus Pixelorama-MCP, konfigurasi MCP, atau project Pixelorama.

### Troubleshooting

| Gejala | Penyebab umum | Perbaikan |
|---|---|---|
| Skill tidak muncul | Path salah, file bukan `SKILL.md`, atau tidak ada `description` | Pastikan `<skills-dir>/<nama>/SKILL.md` dan frontmatter punya `description` |
| Skill tidak muncul di Gemini | Skill dibungkus satu folder lagi | Taruh 13 folder skill langsung di `.agents/skills/` |
| Skill terbaca tapi isi salah | Ada skill lain dengan ID sama | ID adalah nama folder terakhir; cek duplikat di folder project dan global |
| Link `../rules/` putus | Hanya folder skill yang dicopy | Copy juga `rules/` dan `README.md` |
| `list_canvases` gagal | Pixelorama tertutup, PixMcpBridge mati, atau MCP belum tersambung | Buka Pixelorama, aktifkan extension, cek status MCP di agent |
| Tool tidak dikenali | Versi Pixelorama-MCP terlalu lama | Perbarui MCP dan skill pack |
| Perubahan tidak terbaca | Agent belum reload | Reload/restart agent |

### Fallback untuk agent tanpa dukungan `SKILL.md`

Kalau agent belum membaca Agent Skills, tetap bisa memakai pack ini sebagai
instruksi biasa:

1. Simpan pack di dalam project, misalnya `tools/pixelorama-skill-pack/`.
2. Tambahkan instruksi di `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, atau file rules
   agent tersebut:

   ```text
   Untuk pekerjaan pixel art dengan Pixelorama, baca
   tools/pixelorama-skill-pack/README.md terlebih dahulu.
   Untuk tugas menggambar, baca dan ikuti
   tools/pixelorama-skill-pack/draw/SKILL.md.
   Untuk review, baca tools/pixelorama-skill-pack/review/SKILL.md.
   ```

3. Pastikan MCP `pixelorama` tetap terdaftar di agent tersebut.

Fallback ini tidak sekuat progressive disclosure native, tetapi semua prosedur
dan aturan tetap bisa dipakai.

### Referensi instalasi

- OpenCode: <https://opencode.ai/docs/skills>
- Claude Code: <https://code.claude.com/docs/en/skills>
- Codex: <https://learn.chatgpt.com/docs/build-skills>
- Cursor: <https://cursor.com/docs/skills>
- Windsurf: <https://docs.windsurf.com/windsurf/cascade/skills>
- Amp: <https://ampcode.com/docs/customize/skills>
- Pixelorama-MCP: <https://github.com/abidoo22/Pixelorama-MCP>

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

The skill ID is the folder name: `studio`, `draw`, `review`, and so on.
Invocation syntax depends on the agent — `@studio` in OpenCode, `/studio` in
Claude Code, `$studio` in Codex, or a picker in Cursor/Windsurf. The
`pixelorama:` prefix in this table is documentation only, not part of the ID.

## Before the first tool call

The compatibility guide below is the authoritative tool reference: connection
check, 0-based indices, `.pxo` paths, palette semantics, the grid →
`draw_pixels_fast` recipe, preview/readback/diff/compare recipes, validation,
export, and the list of features the MCP does not provide.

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

## Pixelorama MCP compatibility guide

This pack drives **Pixelorama** through the installed `pixelorama` MCP server
([Pixelorama-MCP](https://github.com/abidoo22/Pixelorama-MCP)).
It does not use Aseprite, headless Aseprite, `.aseprite` documents, or the
Aseprite gallery contract.

All tool names below are MCP tool names. Depending on the client, they may be
exposed as `pixelorama.create_canvas`, `pixelorama_create_canvas`, or simply
`create_canvas`; use whatever prefix your client shows. Every tool below is
part of the server's catalog — if a name is not here, do not invent it.

### Before anything: connect and read

```text
list_canvases
get_canvas_info
```

`list_canvases` is the health check: if it fails, Pixelorama is not running,
the bridge extension is disabled, or the MCP server cannot reach it. Stop and
tell the user what to fix. There is **no headless mode** in this MCP.

Then read what already exists:

```text
describe_canvas
get_layers
get_frames
get_animation_tags
list_palettes
get_palette_colors
```

Never assume layer names, frame counts, or palette contents. Drawing into the
wrong layer is the most common way an agent damages a user's file.

### Non-negotiable differences from Aseprite

| Topic | Pixelorama MCP |
|---|---|
| Frame / layer / tag indices | **0-based everywhere** |
| Project file | `.pxo` via `save_project` |
| Colour mode | Always RGBA; no indexed mode |
| Palette | A reference, not a drawing lock. Snap afterwards with `remap_to_palette`; verify with `validate_sprite` |
| One undo step | One `batch_commands` call or one `draw_pixels_fast` call |
| Selection | Some tools honour it (`transform_selection`, `apply_gradient`, `apply_dithering`), most draw tools do not. Scope edits by **layer + coordinates** |
| Groups | `create_layer_group` exists, but there is no MCP tool to move an existing layer into a group. Use flat, uniquely named layers for rigs |
| Animation timing | `set_fps` plus `set_frame_duration` multipliers, not milliseconds |
| Tags | `add_animation_tag` has from/to only; no direction or loop flag |

### Canonical recipes

#### Create, save, open

```text
create_canvas(width: 32, height: 32, name: "knight")
save_project(path: "/home/user/art/knight.pxo")
open_project(path: "/home/user/art/knight.pxo")
```

`create_canvas` opens a new tab. `save_project` without a path saves a project
that already has one. Save before exporting: export tools do not save the
document.

#### Target a layer and frame

Most drawing tools accept `layer` and `frame` directly. This is safer than
switching the active cel first:

```text
draw_rect(x: 8, y: 8, width: 16, height: 16, color: "#5f574f", layer: "base", frame: 0)
```

Layer handles may be an index, a stable ID, or a name. Prefer the name. If two
layers share a name, use the stable ID returned by `get_layers`.

#### The grid loop: ASCII rows to pixels

There is no grid drawing operation. The equivalent is a flat
`[x, y, "#hex", ...]` array for `draw_pixels_fast`.

```js
// rows are top-to-bottom; every row must have the same width
const rows = [
  "....OOOO....",
  "..OOOOOOOO..",
  ".OOOOOOOOOO.",
  "OOOOOOOOOOOO",
  "OOOOOOOOOOOO",
  ".OOOOOOOOOO.",
];
const legend = { O: "#5f574f", ".": "#00000000" };
const origin = { x: 8, y: 10 };

const data = [];
rows.forEach((row, dy) => {
  [...row].forEach((ch, dx) => {
    const color = legend[ch];
    if (color === undefined) throw new Error(`unknown glyph ${ch}`);
    data.push(origin.x + dx, origin.y + dy, color);
  });
});

// send data to draw_pixels_fast with the target layer/frame
```

Important:

- Every row must be the same length. Reject ragged input instead of guessing.
- A `.` cell is sent as `#00000000` **when the edit should erase**. If you
  only want to add pixels over existing art, omit transparent cells from
  `data` instead.
- `draw_pixels_fast` is a single undo step. For a large canvas, chunk the
  array at roughly 15,000 pixels per call.
- To read a region back in the same shape, use `get_region`; it returns a 2D
  matrix of hex colours. `get_canvas_snapshot` returns an indexed grid plus a
  colour table if you prefer indices.

#### Batch shapes and text

`batch_commands` runs up to 200 Pixelorama tool calls in order in one round
trip. It is the replacement for a multi-op `draw` call:

```json
{
  "operations": [
    { "tool": "draw_rect", "params": { "x": 11, "y": 12, "width": 10, "height": 10, "color": "#5f574f", "layer": "base" } },
    { "tool": "draw_ellipse", "params": { "cx": 16, "cy": 7, "rx": 4, "ry": 4, "color": "#5f574f", "layer": "base" } },
    { "tool": "draw_text", "params": { "text": "LV 3", "x": 8, "y": 2, "scale": 1, "color": "#ffffff", "layer": "ui" } }
  ]
}
```

`batch_commands` does not allow nested `batch_commands` or `eval_gdscript`.
`draw_text` returns a `bounding_box` in its response; use it to centre text.

#### Preview and inspect

```text
capture_canvas_image(scale: 4)
fit_viewport
```

`capture_canvas_image` returns a real image artifact of the composited visible
layers. Use `scale: 1` for the honest read and `scale: 4` or `8` for pixel
inspection. `fit_viewport` is for the user's editor; call it when finished.

For exact pixels:

```text
get_region(x: 8, y: 10, width: 12, height: 6, layer: "base", frame: 0)
get_canvas_snapshot(x: 0, y: 0, width: 32, height: 32)
```

#### Diff an edit

There is no native diff tool. Snapshot the layer before editing, then compare
the edited cel against the snapshot with `eval_gdscript`:

```text
duplicate_layer(index: "base")
# get_layers now shows the duplicate; use its stable ID or new name
set_layer_name(index: "<duplicate id or name>", name: "snapshot-base")
set_layer_visibility(index: "snapshot-base", visible: false)
```

Make the edit. Then:

```gdscript
func run(api, image: Image, project, params: Dictionary) -> Dictionary:
    var other: Image = api.get_layer_image(params.get("snapshot", "snapshot-base"))
    var min_x: int = 1 << 30
    var min_y: int = 1 << 30
    var max_x: int = -1
    var max_y: int = -1
    var changed: int = 0
    for y in range(image.get_height()):
        for x in range(image.get_width()):
            if image.get_pixel(x, y) != other.get_pixel(x, y):
                changed += 1
                min_x = mini(min_x, x)
                min_y = mini(min_y, y)
                max_x = maxi(max_x, x)
                max_y = maxi(max_y, y)
    if changed == 0:
        return { "changed": 0 }
    return {
        "changed": changed,
        "bounds": { "x": min_x, "y": min_y, "width": max_x - min_x + 1, "height": max_y - min_y + 1 }
    }
```

Pass `{ "snapshot": "snapshot-base" }` as `params`, and target the edited layer
with `layer`. Delete `snapshot-base` when done. If the bounds span the whole
sprite after a hand edit, something else moved.

#### Compare against a reference

There is no side-by-side `compare` tool. The reliable recipe:

1. Add a reference layer: `add_layer(name: "reference")`.
2. `import_image(file_path: "...", create_new_canvas: false)` with the reference
   layer active.
3. Set its opacity to about 0.4 and capture; toggle it to compare.
4. Draw on the art layer, not the reference layer.
5. Hide or delete the reference layer before export.

For a storyboard with one panel per frame, `import_spritesheet` is better: give
it the panel width/height and it imports each panel as a sequential frame. It
slices but does not rescale, so pre-scale the panels to the canvas size first.

#### Filmstrip and onion skin

`capture_canvas_image` captures one frame. For a filmstrip:

```text
export_animation(mode: "spritesheet", prefix: "walk", columns: 8, exact_path: "/tmp/walk-strip.png")
```

Then read the PNG. For onion skin, `set_onion_skinning(enabled: true,
past_frames: 1, future_frames: 1)` turns on the editor overlay; a subsequent
`capture_canvas_image` may or may not include that overlay. If it does not,
inspect neighbours with `get_region` on each frame instead.

#### Palettes and ramps

```text
suggest_palette(theme: "PICO-8")
create_palette(name: "knight", colors: ["#1d2b53", "#7e2553", "..."])
switch_palette(name: "knight")
generate_color_ramp(base_color: "#c04030")
add_palette_color(colors: ["#...", "#..."])
get_palette_usage(top: 32)
validate_sprite(palette: "knight", all_layers: true)
```

There is no `sample_palette` from an image. Import the reference, then read its
colours with `get_palette_usage`. There is no ΔE near-duplicate analyzer; list
colours and judge them by eye or with `validate_sprite`.

To snap existing art onto a palette:

```text
remap_to_palette(palette_colors: ["#1d2b53", "#7e2553", "..."], layer: "base")
```

`remap_to_palette` works on a whole cel, not a selection.

#### Frames, tags, cels, timing

```text
add_frame(after_frame: 0, count: 7)
duplicate_frame(index: 0, count: 1)
delete_frame(index: 3)
copy_cel(src_frame: 0, dst_frame: 2, src_layer: "arm-near")
transform_cel(dx: 2, dy: -1, layer: "arm-near", frame: 2)
tween_cel(src_frame: 0, dst_frame: 4, layer: "cape", dx: 0, dy: 3)
clear_cel(frame: 3, layer: "base")
set_fps(fps: 12)
set_frame_duration(frames: [0, 1, 2, 3], duration: 1.5)
add_animation_tag(name: "walk", from_frame: 0, to_frame: 7)
get_frames
get_animation_tags
```

`set_frame_duration` sets a **multiplier** relative to `1/fps`. At 12 fps a
multiplier of 1 is 83 ms; 1.5 is 125 ms. There is no `oscillate`; use
`tween_cel` or a small `eval_gdscript` pass.

#### Validate

```text
validate_sprite(all_layers: true, all_frames: true, palette: "active")
```

It reports enclosed holes, orphan pixels, unique colour count, bounding boxes,
and palette compliance. It does **not** have `expect`, `layerFrames`, or
`mustNotOverlap`. For overlap checks, use `get_layer_markers` on each layer and
compare the coordinate sets for the same frame.

#### Export

| Target | Call |
|---|---|
| Single PNG | `export_image(path, frame, scale)` |
| Per-frame PNGs | `export_animation(path, prefix, mode: "frames")` |
| Spritesheet | `export_animation(path, prefix, mode: "spritesheet", columns, tag, exact_path)` |
| Aseprite-compatible atlas JSON | `export_aseprite_json(target_dir, base_name)` |
| Animated GIF / APNG | `export_gif(path, scale, tag)` / `export_apng(...)` |
| Godot `SpriteFrames` | `export_godot_spriteframes(target_dir, sprite_name, animation_name, fps, loop)` |
| Tileset PNG + JSON | `export_tileset(export_path, tile_size, generate_metadata)` |
| Godot `TileSet` | `export_godot_tileset(target_dir, tileset_name, tile_size)` |
| Editable source | `save_project(path)` — the `.pxo` is the asset |

There is no `byTag` split, `padding`, slice/9-patch export, or wangset/blob47
export. Export each tag as its own spritesheet with `export_animation(tag: …)`.

### What the MCP does not do

| Missing | Workaround |
|---|---|
| Headless / detached mode | Work only against the live Pixelorama instance; if the bridge is down, stop |
| `preflight` | `list_canvases` / `get_canvas_info` |
| `look diff` | Snapshot layer + `eval_gdscript` |
| `look compare` | Hidden reference layer + `capture_canvas_image` |
| `look filmstrip` | `export_animation(mode: "spritesheet")` |
| `look onion` capture | `set_onion_skinning` + capture, or inspect each frame |
| `validate expect` | `validate_sprite` + `get_layer_markers` |
| Tileset packing / dedupe / autotile | `create_tileset_canvas`, `check_seamless_tile`, `export_tileset`; author tiles manually |
| Slices / 9-patch / atlas padding | Export per tag; keep the `.pxo` as the source |
| `sample_palette` from an image | `import_image` + `get_palette_usage` |
| 2,000 Lospec palettes | `suggest_palette` + your own `create_palette` |
| Gallery submission | Removed from this pack; save `.pxo` and export |

## Layout

```
README.md              this file: install, skills, and MCP compatibility guide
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

## Attribution

This skill pack is a Pixelorama-MCP adaptation of
[`with-pebbly/aseprite-ai-artist`](https://github.com/with-pebbly/aseprite-ai-artist).

The original skill texts and the 62 files under `rules/` are © 2026
with-pebbly and contributors, released under the MIT License. The full license
text is in `LICENSE`.

Pixelorama-MCP is an independent open-source project:
[`abidoo22/Pixelorama-MCP`](https://github.com/abidoo22/Pixelorama-MCP), also
MIT licensed. This pack is not affiliated with or endorsed by Orama Interactive
(Pixelorama) or by with-pebbly.

Pixelorama is a trademark of Orama Interactive. Aseprite is a trademark of
Igara Studio S.A. This project is not affiliated with either.

## License

MIT. See [LICENSE](LICENSE) for the full text.
