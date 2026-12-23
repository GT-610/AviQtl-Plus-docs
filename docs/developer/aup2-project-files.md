---
title: AviUtl2 project files (.aup2)
description: What Freya NLE reads from AviUtl2's text project format, and what is still missing.
---

# AviUtl2 project files (`.aup2`)

AviUtl2 writes projects as a text document rather than a binary container: UTF-8 without
a BOM, CRLF line endings, one `[section]` per scene, object or effect, and `key=value`
lines inside.

```text
[project]            version, current scene, project path
[scene.N]            frame size, rate, audio rate, tempo grid
[ObjectID]           layer, frame range, selection
[ObjectID.EffectID]  effect.name plus that effect's items
```

The format notes this reader follows come from `aviutl2-api` (MIT), whose
`docs/aup2_format_specification.md` records the layout from real open/save results and
whose repository ships the fixtures the sample check reads. AviUtl2's own documentation
describes the object and effect model but not this file layout.

## What the reader does today

`freya_nle_core::exo::parse_aup2` reads the whole document into a typed model:

- Project version, current scene and the recorded path.
- Every scene's frame size, rate, audio rate and tempo grid.
- Every object's layer, frame range and selection state, in id order.
- Every effect with its `effect.name`, disabled marker and all items, in effect order.
- Sections and items the model does not know, kept verbatim so importing a project never
  loses plugin data.

Values keep their file form on purpose. A static value is a decimal, an animated value is
`start,end,motion,parameter`, a colour is six hex digits that must not be read as a
number, and text uses the documented `\n` and `\\` escapes. `parse_aup2_number` reads the
leading number of either value form, and `Aup2Effect::text` resolves the escapes.

The reader rejects input instead of guessing when a line is malformed, when a number or
frame range does not parse, when two effects share an id, or when an effect names an
object that does not exist. A section whose dotted name is not two numbers is kept as
unknown data rather than mistaken for an effect.

## What is imported

The reader is the first half; `freya-nle-app/src/aup2_import.rs` turns it into clips.
**File → Open AviUtl2 Project File...** (or dropping the file on the timeline) builds a
project, selects the scene AviUtl2 was showing, and resolves media paths against the file's
directory. What is translated:

- Text, figure, image, video and audio input objects, with their path, text, font, colour,
  size, aspect, stroke and volume/pan items. A combined `映像再生` media object becomes a
  video object; its audio stream is not imported and the report says so.
- 標準描画 as the transform: position, centre, X/Y/Z rotation, scale, opacity from
  AviUtl2's transparency, and the blend mode when the transform declares it.
- The scene's frame size, rate, audio rate and tempo grid; the project settings come from
  the first scene. An object's `frame` may carry section boundaries between its first and
  last frames (`start,section…,end`); the clip spans the whole range and keeps the
  boundaries as `aup2.frameSections`.
- An animation entry the configured AviUtl2 package ships (`script.anm2`) runs through the
  same sandbox as an ExEdit script: the entry's trackbar and checkbox labels are the item
  names the project stores, and its body uses the API both formats share (`obj.ox`, `rand`,
  `obj.totaltime`, …). On a media object it attaches to that clip; as a filter object it
  attaches to a frame-buffer clip and animates the composition below. In the shipped
  AviUtl2 2.0 package 22 of the 29 built-in animation entries evaluate with their default items;
  items declared with `--value`/`--select` arrive through the dialog block, and entries
  that read pixels use the raster retry the renderer already supplies. The remaining ones
  need a pixel shader or a filter this runtime does not carry, and fail with a named error
  instead of drawing something wrong.
- A filter object — an object whose first effect is a mapped filter, with or without the
  `フィルタオブジェクト` wrapper — becomes a frame-buffer clip: the buffer captures the
  composition below and the filters run over it, which is what a filter object does.
- `グループ制御` and `カメラ制御` filter objects become GroupControl and camera_control
  clips: position, target, rotations, tilt, field of view and 対象レイヤー数 map to the
  catalogue parameters. A layer count of `0` means "every layer below" in AviUtl2 and
  becomes the timeline's maximum. Depth of field has no counterpart and is reported.
- `clipping.upper` becomes the clip's clip-by-upper flag (AviUtl2's 上のオブジェクトで
  クリッピング). The other object-level routing keys — `camera`, `clipping`, `group.control`,
  `focus`, `label` — have no field here and are kept verbatim as `aup2.<key>`. AviUtl2 reads
  them as booleans (or a label string) with the defaults `camera=1`, `group.control=1`,
  `clipping=0`, `clipping.upper=0`, which AviUtl2 2.0's loader confirms.

Everything else stays a **disabled placeholder** with its name and raw items, so an
unmapped filter is visible in the stack instead of silently dropped.

## What is not imported

- **Filter effects outside this table.** Filters whose items mean the same thing map onto the catalogue:
  色調補正, 単色化, ぼかし, モザイク, クリッピング, 縁取り, ドロップシャドウ, 方向ブラー,
  斜めクリッピング, and フェード (whose second-based durations become frames). Filters whose parameter model
  differs — クロマキー, ルミナンスキー, 発光, グロー, ワイプ and the rest — stay disabled
  placeholders. The `aviutl2-api` effect profiles are the evidence base for widening the
  table; nothing is guessed in the meantime.
- **Some motions.** A value animated with `直線移動`, `補間移動`, `加減速移動` or
  `瞬間移動` becomes a two-keyframe segment with the matching interpolation. Other motions
  — `曲線移動` (bezier timing), `反復移動`, `ランダム移動`, `回転` — import at their first
  frame with the raw value kept on the effect, because their timing cannot be reproduced
  from the item alone.
- **Scene association.** The reference parser assigns every object to the first scene and
  leaves the association TODO; the format does not put a scene number on an object section.
  This import does the same: every object lands in the first scene and additional scenes
  arrive empty.

Anything beyond that is a guess, and a guessed unit or item name produces the kind of
wrong picture the rest of this compatibility work is careful to avoid.

## Verifying against real files

The unit tests build a project from the documented layout. A second check parses real
files:

```sh
AUP2_SAMPLES=/path/to/aviutl2-api/tests/fixtures \
    cargo test -p freya-nle-app --test aup2_samples -- --ignored --nocapture
```

It parses and plans every `.aup2` below the directory, checks the result is a document the
project reader and render planner accept, and fails if a project, object, effect or clip
disappears. With `AUP2_SCRIPT_ROOT` pointing at an AviUtl2 installation, the check also
resolves the package's `script.anm2` entries. The event
log prints the counts, so a layout change shows up as a number rather than a wrong picture.
