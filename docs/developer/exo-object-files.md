---
title: AviUtl object files (.exo)
description: How Freya NLE reads AviUtl ExEdit object files, and exactly what it translates.
---

# AviUtl object files (`.exo`)

AviUtl ExEdit can save a selection of objects as an **object file** with the `.exo`
extension: a small text document that carries object positions, layer numbers, the
filter stack of each object, and every parameter value. Freya NLE **reads** that format,
so existing AviUtl material can be brought into a project.

This is the **compatibility** path, and it runs one way. ExEdit's object model is narrower
than this project's, so an import translates what it can prove and turns anything else into a
disabled placeholder rather than guessing. Writing an object file back out would have to drop
whatever Freya NLE can express and ExEdit cannot, so Freya NLE does not write one: use a
[fragment](./fragment-files) to move work between projects.

- **File → Import AviUtl Object File (Compatibility)…** appends the file's objects after the current
  scene's last object, as a single undoable edit.
- **Dropping an `.exo` file on the timeline** places the file at the pointer, anchored at its
  earliest object, the way AviUtl does.
- **File → New Project from AviUtl Object File…** starts a project whose resolution, frame
  rate, audio rate, and length come from the file, then imports its objects into the first
  scene, which is what AviUtl's "new project from object file" does.

To open a whole AviUtl project instead of a selection, see
[AviUtl project files](./aup-project-files): a `.aup` file is a binary container of
scenes, and the import converts each scene through this same object translation.

These commands work on the object file and the configured AviUtl package: a custom
object whose script the package carries is imported as a running ExEdit script, and an
animation effect whose script resolves runs as a transform mutation (see
[ExEdit script execution](#exedit-script-execution) below). They do not make Freya NLE
load AviUtl plugins.

## What the format contains

```text
[exedit]
width=1280
height=720
rate=30
length=120
...
[0]              ; one object: 1-based start, end, and layer
start=11
end=40
layer=3
[0.0]            ; the object itself: text, shape, image, video, audio, ...
_name=文本
text=604f7d59
[0.1]            ; an effect in stack order
_name=模糊
范围=8
[0.2]            ; the drawing/transform filter, always last
_name=标准属性
X=100.0
...
```

Keys are not quoted and a value may itself contain `=`, so a line splits on its first
`=`. Frames and layers are 1-based on disk, which is why an object at `start=11` begins at
frame 10 in Freya NLE. A trackbar that animates is stored as
`start,end,motion,parameter`, for example `X=100.0,300.0,15@easing_普通@uf_easing,16`.

## Text encoding

AviUtl writes strings in the operating system's ANSI code page, not in Unicode. The
Chinese translation packs therefore produce GBK, a stock Japanese install produces
CP932 (the code page usually called Shift-JIS), and hand-edited files are often UTF-8. The importer detects the encoding per file,
so a file from either pack reads correctly without asking the user which one it is.

## What is translated

| ExEdit object or filter | Freya NLE result |
| --- | --- |
| 文本 / テキスト | Text object: text, font, size, colour, outline colour, bold, italic, letter and line spacing, alignment |
| 图像 / 画像, 视频 / 動画, 音频 / 音声 | Image, video, or audio object, with the referenced path taken from the object's binary data |
| 图形 / 図形 | Shape object: the built-in figure type becomes a regular polygon. The stored value counts from zero in the order the dialog lists them — 背景 (rectangle), 円 (a dense polygon), 四角形, 三角形, 五角形, 六角形, 星型 — and `大小` / サイズ is the drawn half-extent, `长宽比` / 縦横比 the aspect, `线宽` / ライン幅 the stroke |
| 标准属性 / 標準描画 (drawing) | Transform effect: position, scale, opacity, Z rotation, blend mode |
| 模糊, 边缘模糊, 马赛克, 单色化, 裁剪遮罩, 斜向裁剪, 色调修正, 淡化, 锐化, 振动, 镜像, 极坐标变换, 光栅, 方向模糊, 放射模糊, 镜头模糊, 发光, 辉光, 扩散光, 提取边缘, 噪波, 描边, 阴影, 色度键, 亮度键, 渐变, 图像拼贴 | The matching built-in effect, with parameters converted to our units |

An animated trackbar becomes a two-point keyframe track: the start value at frame 0 and
the end value at the object's last frame.

### Filter names are localized

AviUtl resolves a filter by its localized `_name`, so the CN pack writes `标准属性` where
stock ExEdit writes `標準描画`. The importer accepts every spelling it knows and treats them
as the same filter.

## Adding a translation

Mapping is data, not code. An object or filter is translated only when both its name and its
parameter semantics are known, so a new entry needs evidence for each.

1. Find the filter in ExEdit's own table. It lists the localized display name, every trackbar
   name with its default, every check name, and the flags word; `exo_mapping.rs` mirrors the
   parts the importer needs.
2. Match the parameter names against the catalogue effect's own parameters, and use the
   stored defaults as a check on the scale: a percentage stored as `1000` in ExEdit and `100`
   in our catalogue means a scale of `0.1`. A default that disagrees is not automatically a
   problem - two effects can use different default blur radii - but it means the scale has to
   be justified some other way, usually by the same quantity appearing at the same scale
   elsewhere in the table. When nothing justifies it, the filter stays a placeholder.
3. Add a `FilterMapping` (or an `ObjectMapping` / figure type) with the Chinese, Japanese, and
   English spellings. The CN pack, stock ExEdit, and some tools each spell names differently.
4. Import a file that contains the filter, with `AVIUTL_SAMPLES` pointing at an AviUtl
   package: `cargo test -p freya-nle-app --test exo_samples -- --ignored`. The test imports every
   shipped file and checks that each object becomes a clip with the placement the file gave it
   and that nothing preserved was dropped, so a filter that stops translating shows up here
   rather than in someone's project.

Objects created in Freya NLE use the first alias when no source spelling exists, so put the
name the pack writes first.

## What is preserved but not rendered

Unresolved scripts, unsupported script versions and filters without a confirmed mapping
become **disabled placeholders**. Their original names, script identifiers, parameters,
tracks, checkboxes and binary data remain inspectable as read-only rows in the stack.
They do not affect the picture.

Resolved classic custom objects and animation effects instead have editable controls
(see below). Built-in figures use the mappings above.

When an import leaves placeholders behind, Freya NLE shows a report naming each object or
filter it preserved. For a script-backed effect the note names the script, because that is the
file the user would have to install for the object to work. A clean import stays silent, so the dialog only appears when the picture
may differ from AviUtl.

The importer never guesses. A filter whose parameter meanings are unconfirmed would
otherwise silently change the picture, and a wrong render is much harder to notice than a
disabled entry in the stack.

Each object also carries routing flags: `group` binds it to a group control, `clipping` is
ExEdit's 上のオブジェクトでクリッピング and becomes the clip's clip-by-upper-object field,
`audio` marks it as an audio object, and `chain` and `camera` change what it applies to. The
remaining flags are stored on the clip in its extra fields rather than being dropped. The
object file's `overlay` field is not clipping: ExEdit's writer emits `overlay=1` for every
media or media-filter object whether or not it is clipped, and writes a separate
`clipping=1` when clipping is on.

ExEdit also appends bookkeeping filters of its own — 上层物件缓存 (an upper-object buffer) and
the frame-buffer capture. They carry no artist intent and AviUtl never shows them as editable
entries. They are skipped: adding them to the stack would show a filter AviUtl never
displayed, and they carry nothing a renderer needs.

## ExEdit script execution

A カスタムオブジェクト / 自定义物件 whose script the configured package carries is
imported as a clip of type `aviutl_script` instead of a placeholder. The clip's own
effect holds the script's Lua body, its track and check values, the `--param` block,
and the paths to the two module directories ExEdit searches. **Module files are not
bundled.** At evaluation time `require` reads them from the stored directories. A script
that needs a module fails if the file is no longer accessible there.

Each script body must fit in 256 KiB. An import can embed up to 16 MiB of source,
counting each occurrence. Enabled scripts take priority over disabled ones. Entries that exceed either
limit remain disabled placeholders with their original values and a reason in the report.

At render time the bake produces a `ScriptRenderPlan` per frame and the preview worker
runs the script in a sandbox — the same contract the motion runtime proved: a fresh Lua
5.1 VM per call, an instruction budget, `require` restricted to the two module roots,
and `pcall`/`loadstring`/`math.random` removed so a budget exhaustion cannot be caught and no
nondeterminism can enter the render. The draws the script emits are rasterized into a
scene-sized texture and composited under the object's own transform and effect stack.

What runs today:

| API | State |
| --- | --- |
| `obj.ox…rz`, `zoom`, `aspect`, `alpha`, `cx`/`cy`/`cz` | Read and written; each draw snapshots the state |
| `obj.x/y/z`, `obj.trackN`, `checkN`, `param`, `frame`, `time`, `totalframe`, `screen_w/h`, `layer`, `index`, `num` | Supplied per frame |
| `--dialog` values (`spacex`, `color1`, …) | Prepended to the body as Lua, the way ExEdit runs them: table literals arrive as tables and `local` declarations (how checkbox defaults are written) reach the body. A block that is not valid Lua falls back to a typed parse of the plain values |
| `obj.load("figure", …)` | The built-in figures of both packs; `size` is the drawn half-extent |
| `obj.load("image", path)` | Resolved against the script's directory and the package's script root; both path separators work. Preview returns `false` on missing or undecodable input, otherwise sets `obj.w/h` |
| `obj.load("text", …)`, `obj.setfont`, classic decoration 0–4 | Through the shared text rasterizer; `speed`/`time` clip the string; alignment 0–8 sets the anchor on both axes |
| `obj.draw([ox,oy,oz,zoom,alpha,rx,ry,rz])` | Multiple draws per frame, in emission order; an object that loads without drawing gets its end-of-script draw |
| `obj.drawpoly(x0,y0,z0, …, x3,y3,z3[, u,v,…, alpha])` | Maps the resource onto a parallelogram at Z = 0. Nonzero depth, non-affine destination or UV mappings, degenerate UVs and table/vertex-list forms are unsupported |
| `obj.setoption("blend", …)`, `("drawtarget", …)` | `0…4` (`normal`/`add`/`sub`/`multiply`/`screen`) blend per draw; `tempbuffer` draws land in the virtual buffer |
| `obj.effect()`, other `setoption` calls | The no-argument form continues the object’s stack. Named effects fail as unsupported. Other options are recorded but not applied |
| `obj.rand` / `rand` | Deterministic per object, frame, and seed — ExEdit's documented property — with this runtime's own sequence |
| `obj.getvalue("x"…"alpha", "zoom")`, trackbar reads | The object's evaluated standard-drawing outputs at this frame; `zoom` keeps `obj.getvalue`'s 100-based unit |
| `obj.getvalue(field, time)` | Samples the active transform at the nearest frame using standard drawing’s interpolation and expressions. Keys hold at the endpoints, but expressions keep advancing within the clip. Constant fields keep their value |
| `obj.setanchor` | An editor affordance: the stored values already arrived through the parameter injection, so rendering does nothing |
| `obj.getoption("camera_param")` | The scene camera covering this layer, as a table (the distance and billboarding scripts read it); empty when no camera targets the layer |
| `obj.getoption("script_name")`, `("section_num")` | The script's own stored identifier; sections are 1, since only endpoints were imported |
| `obj.copybuffer` (obj ↔ tmp/cache), `obj.load("tempbuffer")` | Transfers run in draw order. Copying to `obj` snapshots the source at that point; later writes to the source leave the copy intact |
| Bare calls (`load`, `draw`, `setoption`, `effect`, `copybuffer`, `drawpoly`, `setfont`, `getoption`, `getvalue`, `setanchor`, `rand`) | ExEdit registers every drawing API as a global too; both spellings work |
| `obj.getpixel`, `obj.getpixeldata`, `obj.putpixeldata`, `obj.pixeloption` | Classic ExEdit reads the **current image** — the loaded resource — not the frame. For figures, text or buffers the rasterizer supplies pixels for one retry. For buffers it replays only the draws and transfers preceding the read (`getpixel` size and colour/rgb forms, `getpixeldata` returns 1-based RGBA userdata; `putpixeldata(data)` snapshots it for subsequent reads, draws and buffer copies. Native DLL calls and target/size overloads are unsupported) |
| `obj.getvalue` effect-pair/layer/section forms, the frame buffer, `obj.load("movie")`, `obj.getaudio` | **Unsupported**: the evaluation fails, the layer renders nothing, and the decode error names the clip and the API |

Honest gaps, not silent approximations:

- Text loads report `obj.w`/`obj.h` as 0 (fonts measure in the render crate; three of
  the shipped package's eight text-loading scripts read them).
- ExEdit's 減算 blend has no rasterizer equivalent and uses the nearest mode.
- Vertical writing (align 9 and above) fails the draw rather than rendering a
  horizontal guess.
- An ExEdit2 `*2` script imports as a placeholder: it runs against the ExEdit2 API
  surface, which this runtime does not carry.

The rasterizer rejects canvases larger than 8192 pixels on either axis rather than
changing the coordinate system. Script buffers share a 512 MiB limit, including temporary
self-copies. Each raster pass allows up to 512 MiB of cumulative buffer transfers,
including resource rasterization and pixel conversion. Replacing a buffer does not
refund this allowance. Draws and transfers share immutable payloads; each output can retain up to
8 MiB of distinct strings and 256 MiB of pixel data.

Preview decodes image files directly. Figure, text and buffer reads share one raster retry
per layer, sharing the same instruction budget. A second distinct raster request fails
rather than reading stale pixels. `getvalue("time")` is object-relative. Timed trackbar
queries are unsupported; they never fall back to the current frame. Range-form controls
use the same keyframes and motion sampling as other imported tracks. Integer checks are
true when nonzero, including `100`.

A running script's trackbars and checkboxes are ordinary editable parameters: the
import starts with declared defaults and applies valid overrides, preserving the raw
values separately. The report counts enabled scripts separately from disabled scripts
with stored bodies. The editor marks active expressions and shows the trackbar result
separately from the editable keyframe endpoints. Legacy projects populate missing editable controls from valid raw values without
replacing existing edits. Dialog fields preserve literal table defaults and embedded semicolons.

A script that fails at decode surfaces as `clip #N (ExEdit script name): error`, the
same contract as a failed media decode, so a picture that differs from AviUtl is
visible and named rather than silently approximated.

### Animation effects

An アニメーション効果 filter whose script the package carries imports as an
`aviutl_anm_script` effect in the stack position the file gave it. At bake time the
script runs with `obj` starting at ExEdit's animation state — offsets zero, zoom and
alpha at one — and `obj.getvalue` reading the object's own standard-drawing outputs.
What it mutates folds into the layer transform: `ox…rz` add, `zoom` and `alpha`
multiply. Chained scripts each read the same base and their mutations accumulate.

Both script types read standard drawing before animation, group transforms and layer
offsets. Timed expression calls and reference lookup spend the caller's instruction
budget. Repeated queries for the same field and frame reuse the result within a run.
Hidden preview layers do not spend the shared animation instruction budget.
A script that fails, emits draws or produces a non-finite transform leaves the layer
unchanged. Animation scripts cannot replace the object's picture or change its pivot
(`cx`/`cy`/`cz`) or aspect ratio.

In AviUtl_CN 1.17b, 359 of 1,034 entries completed the first evaluation at frame 0 with
default controls. Of 838 animation entries, 190 completed without drawing. Of those, 40
changed the layer transform at frame 0, 15 or 29 of a 30-frame clip. These probes do not
compare rendered images with AviUtl. Set `AVIUTL_REFERENCE_CN=1` alongside
`AVIUTL_SAMPLES` to check the fixed thresholds for the unmodified CN 1.17b corpus.
Other packages use percentage checks without those thresholds.

## Limitations worth knowing

- **Scene-change scripts are not executed.** Custom objects and animation effects run
  (see below); a シーンチェンジ script still imports as a placeholder.
- **Motion identity is approximate.** A trackbar's motion is stored as a label inside an
  easing script, not as a curve identifier. Labels that clearly mean linear, accelerate,
  decelerate, or both are converted; anything else becomes linear and keeps its original
  text on the keyframe.
- **Bitmap figures are not converted.** A 図形 can also reference a monochrome PNG in the
  `figure` folder; those arrive as placeholders, only the built-in types are translated.
- **Text alignment covers the horizontal choice and drops the vertical one.** ExEdit numbers
  `align` as an index into its 文字揃え list: 0/1/2 are left/centre/right on the top row, 3/4/5
  the same three centred vertically, and so on, with 9 and above meaning 縦書き. The horizontal
  choice is translated; the vertical one and the vertical-writing modes have no counterpart
  here, so those keep the default and the original value stays on the object.
- **Media blobs are read for the path only.** ExEdit stores the referenced file inside a
  per-object binary blob whose layout differs between object types. The importer scans that
  blob for a NUL-terminated path with a media extension and keeps the blob alongside it; the
  path is what the clip actually uses. A file that cannot be found is reported by
  **File → Manage Missing Media**, not silently dropped.
- **An import grows the scene.** If the file reaches past the end of the scene, the scene is
  extended as part of the same undoable edit, so the tail of the import is not hidden behind
  the end of the timeline. A longer scene is never shortened by an import.
- **An import moves rather than overlaps.** When the file would land on frames that
  already hold objects, the whole block moves forward and the report says by how much.
  ExEdit refuses to load onto occupied positions, so laying an import on top would leave
  two objects sharing a layer and a frame.

## Related

- [Fragment files](./fragment-files) — the native format for saving a block of clips.
- [AviUtl operability targets](./operability-targets) — the editing-model goals this
  feature serves.
- [Effects and objects](./effects) — the catalogue an imported object is translated into.
