---
title: AviUtl project files (.aup)
description: How Freya NLE opens an AviUtl project, which parts of it are translated, and what is left behind.
---

# AviUtl project files (`.aup`)

AviUtl saves its work in a **project file** with the `.aup` extension. Unlike an
[object file](./exo-object-files), which is a small text document for a selection of
objects, a project is a binary container: project settings, per-frame editing state,
and one block per plugin that saved something. ExEdit stores the whole timeline —
every scene, layer, object and effect — in one of those blocks, as a binary object
list rather than text.

Freya NLE **reads** that container and opens it as a project:

- **File → Open AviUtl Project File...** reads every scene the file carries and builds a
  new project from them. The project has no file name yet, so the first save offers
  Save As, and media paths resolve against the directory the `.aup` file came from.
- Dropping a `.aup` file on the timeline opens it the same way: a project is
  project-level, so it replaces the editing context instead of adding objects to it.

## What the container holds

| Part | Contents | What the import does |
| --- | --- | --- |
| Header | `AviUtl ProjectFile version 0.18` | Recognises the format |
| `EditHandle` | Project size, frame rate, audio rate, per-frame editing state, pasted images | Reads the project settings and frame count; ignores the editing state |
| Footer and filter blocks | One `FilterProject` per plugin that saved data | Only ExEdit's block is read; other plugins' blocks are skipped |
| ExEdit block | Layer, scene and effect-type tables, then the objects | Converted to the object-file model |

The blocks are compressed with AviUtl's own run-length scheme, so the reader
decompresses every block it needs and never trusts the sizes it reads.

That layout was not inferred from the file alone. AviUtl's own loader and writer in the
Ghidra project for this code base (`aviutl.exe`, `FUN_00423560` and `FUN_00424160`) read
and write exactly the header, the `0x4c09e8`-byte edit handle with its `0x20c`-byte
uncompressed prefix, the per-frame tables, the 96 filter-configuration slots, the 256
pasted images, and the repeated footer; `FUN_00431c20` reads a filter block as an
18-byte `FilterProject 0.1` header, a 4-byte name length and name, a 4-byte data length,
and the compressed data. The reader here follows the same order, and the sample check
below proves a real file reaches the end of it.

## Scenes

ExEdit keeps several scenes in one project, and the import keeps them: each scene
becomes a Freya NLE scene with its own name, frame size and length. The object list is
split by the scene number each object carries, so an object lands in the scene it was
authored in. The project-level size and frame rate come from the container, because a
scene record can leave them at zero.

Frame, layer and scene numbers are 0-based in the file and 1-based in the object model,
so the conversion adds one — the same rule the object-file reader follows.

The scene that was being edited when the project was saved is the one the window selects
after opening, which is what AviUtl does. ExEdit keeps one BPM grid for the whole
project — tempo, base frame and beats per measure — and it becomes each imported scene's
BPM grid, converted to beats per minute and an offset in seconds. ExEdit's XY and camera
grids have no Freya NLE counterpart and are not imported.

Layer names, and the hide and lock flags, are scene data too, so they come along: a named
layer keeps its name in the new scene, and a hidden or locked layer arrives in that state.
A project whose ExEdit build predates the scene table still has objects; it opens as one
scene built from the project settings.

## Objects and effects

The conversion produces the same in-memory object file the `.exo` importer consumes, so
one translation table serves both formats. That means:

- Objects become text, shape, image, video, audio, or script clips exactly as they would
  from an object file, including text bodies, figure types, colours and font names.
- Built-in effects and filters reuse the object-file name mapping. Values are re-keyed
  from the binary slots to ExEdit's parameter names with the scales those parameters use.
- Trackbar motion strings keep their interpolation identifier, so an animated value
  arrives with the same easing an object file would carry.
- Script-backed objects (`カスタムオブジェクト`, `アニメーション効果`, camera effects and
  scene changes) keep the script name and parameter block from their extended data. A
  script the configured AviUtl package provides runs as it would from an object file; a
  missing one becomes a disabled placeholder that names it in the report.
- Media paths are stored in the object's binary payload, so the payload is kept in the
  imported entry the same way an object file's `_exdata` is.

An effect the importer has no confirmed translation for stays a **disabled placeholder**
with its display name, every trackbar and checkbox value, and its binary payload. The
import report counts them and names the script when there is one.

## What is not imported

- **Other plugins' blocks.** A project can contain data saved by PSDToolKit, a preview
  cache plugin, or an output plugin. Those blocks describe that plugin's own state, not
  timeline content, so they are skipped.
- **Per-frame editing state.** Cursor positions, selections, scene zoom, frame marks,
  undo history and the paste board are editor state; a fresh project does not need them.
- **AviUtl's own project settings that Freya NLE does not express**, such as the frame
  selection or the clip-board images.
- **Effects from AviUtl plugins.** Loading a project never loads an AviUtl plugin; an
  effect that came from a native plugin keeps its name and payload as a placeholder, just
  as it would from an object file.
- **Group and camera control objects.** ExEdit's グループ制御 and カメラ制御 affect a
  layer range whose direction is not reconciled with this project's control objects, so
  they stay disabled placeholders instead of moving the wrong layers.

## Text and paths

AviUtl writes strings in the operating system's ANSI code page, so a stock install
produces Shift JIS and a Chinese translation pack produces GBK. The reader samples the
project's own scene, effect and script names, picks the code page that decodes them
cleanly, and decodes every string with it. Media paths keep their original bytes inside
the payload, so they decode with the same code page the source file used.

## Verifying against a real installation

The parser's unit tests build synthetic projects, which exercises the layout but cannot
prove AviUtl writes what the layout says. One check reads a real project instead:

```sh
AVIUTL_SAMPLES=/path/to/AviUtl cargo test -p freya-nle-app --test aup_samples \
    -- --ignored --nocapture
```

It parses every `.aup` below the package, converts each scene, runs the object-file
importer, and fails if a scene or object disappears on the way. The event log prints the
scene and object counts, so a regression in the binary offsets shows up as a changed
count rather than a wrong picture.

### Cross-checking against another reader

AupDotNet is an MIT-licensed .NET library that reads and writes the same projects. Its
repository ships the projects it validates itself with, plus the expected object tables
and the object file it exports per scene. Pointing this test at that data checks this
reader against a second implementation rather than against its own fixtures:

```sh
AUP_REFERENCE=/path/to/AupDotNet/testdata/Exedit \
    cargo test -p freya-nle-app --test aup_reference -- --ignored --nocapture
```

The check compares every object record (flags, frames, chain group, group, layer, scene,
effect count), the scene, layer and motion-script tables, and every converted scene entry
by entry, ignoring only the media payload, which the two implementations keep in different
keys. It is what caught that ExEdit's
"checkbox" slots include dialog buttons with no value, that colours are stored as
RGB bytes, that a script effect's first four bytes are two identifiers rather than one,
and that a chained section takes its enabled state from the first section.

## Adding a translation

Effect slot names live only in ExEdit, so `freya-nle-core/src/exo/aup_effects.rs` mirrors ExEdit's
built-in effect table: one row per registered effect, with its trackbar names and
scales, and its checkbox names, in registration order. A project's binary slots are
matched to that table by slot number first (the display name may be translated) and by
the trackbar and checkbox counts, which are independent evidence. A name match covers a
build that shifted the slots but kept the Japanese names.

When adding an effect, take the parameter names and scales from the same evidence the
object-file mapping uses — the shipped ExEdit table — and add the row in order. Effects
missing from the table still import as placeholders; a wrong row is worse than a missing
one, because it silently maps a value onto the wrong parameter.
