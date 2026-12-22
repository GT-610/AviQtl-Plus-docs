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
- Sections and items the model does not know, kept verbatim so a future importer does
  not lose plugin data.

Values keep their file form on purpose. A static value is a decimal, an animated value is
`start,end,motion,parameter`, a colour is six hex digits that must not be read as a
number, and text uses the documented `\n` and `\\` escapes. `Aup2Effect::number` reads the
leading number of either value form, and `Aup2Effect::text` resolves the escapes.

The reader rejects input instead of guessing when a line is malformed, when a number or
frame range does not parse, when two effects share an id, or when an effect names an
object that does not exist. A section whose dotted name is not two numbers is kept as
unknown data rather than mistaken for an effect.

## What is not imported yet

The reader is the first half of opening an `.aup2` file; it is not wired to the UI.
Turning it into clips needs, at minimum:

- A mapping from AviUtl2's effect and item names to this project's catalogue. The
  `aviutl2-api` effect profiles cover twenty video effects with verified item names and
  units; input effects (text, figure, image, video, audio) and 標準描画 are not covered
  there and need a real project or the native item catalogue.
- Animated values as keyframes. AviUtl2 stores the motion by name (`直線移動`,
  `補間移動`, …), not by ExEdit's numeric identifier.
- A decision about scenes. The reference parser assigns every object to the first scene
  and leaves the association TODO; the format itself does not put a scene number on an
  object section.

Anything beyond that is a guess, and a guessed unit or item name produces the kind of
wrong picture the rest of this compatibility work is careful to avoid.

## Verifying against real files

The unit tests build a project from the documented layout. A second check parses real
files:

```sh
AUP2_SAMPLES=/path/to/aviutl2-api/tests/fixtures \
    cargo test -p freya-nle-app --test aup2_samples -- --ignored --nocapture
```

It parses every `.aup2` below the directory and fails if a project, object or effect
disappears. The event log prints the counts, so a layout change shows up as a number
rather than a wrong picture.
