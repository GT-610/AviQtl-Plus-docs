---
title: Projects and media
description: Set up projects, organize source media, save safely, and relink missing files.
---

::: warning

This page is not finished yet.

:::

# Projects and media

## Project settings

Project width, height, frame rate, and audio sample rate define the editing and
export context. Choose them before detailed editing whenever possible. Changing
settings later can alter framing, timing, or output expectations.

## Project files and source media

An `.freya` project stores editing decisions and references source media by
path. It does not automatically embed every source file. Keep media in a stable
project folder and avoid renaming or moving it during an edit.

Legacy `.aviqtl` projects still open. Normal **Save** keeps writing to the opened `.aviqtl` path; use **Save As** when you want to create a `.freya` file.

```text
my-video/
├── project.freya
├── video/
├── audio/
├── images/
└── exports/
```

## Media library

The timeline window has a docked **Media Library** that lists files the project
knows about, whether or not a clip currently uses them. **View → Media Library**
opens it; the **Media** button in the scene strip toggles it.

- **Add Media…** probes the files once and stores their kind and source length in
  the project. Adding the same file twice updates one row instead of creating a
  duplicate.
- Each row keeps an **In** and **Out** point. Those points are the default range
  for every insert; an image has no seekable source, so its range only describes
  the default clip length.
- **Insert at Playhead** places the selected range at the current playhead and
  selected layer, searching forward for a free place when something is already
  there. **Overwrite** places it at the playhead exactly and replaces what
  occupies that range on the target layer (and the linked audio layer for a
  video). A clip that merely overlaps the range is split at its edge, so the
  part outside the range is kept. Both are one undo step.
- **Group** is a flat, project-scoped label for finding media. An entry belongs to
  at most one group. A group can be created, renamed, removed, or cleared from an
  entry; removing or clearing a group never removes media or touches the timeline.
- The search field matches both the file name and the stored path, and the group
  picker narrows the list further.

The library never owns the timeline: removing an entry leaves every clip alone,
and a clip keeps working when its entry is gone.

## Fragments

A fragment (`.freyafrag`) is a block of clips saved on its own, so it can be used
again in another scene or project. **File → Export Fragment…** writes the selected
clips, or the whole scene when nothing is selected; **File → Insert Fragment…** adds
them back, and dropping the file on the timeline places it at the pointer.

A fragment keeps everything the project keeps, including effects and parameters that
have no AviUtl equivalent, so it is the way work moves between Freya NLE projects.

AviUtl object files (`.exo`) can be imported, but not written: **File → Import AviUtl
Object File (Compatibility)…** brings AviUtl material in, and the report says what it
translated, what runs as an ExEdit script (a custom object or animation effect whose
script the configured package carries), and what it had to keep as a disabled
placeholder.

An AviUtl project (`.aup`) can be opened directly: **File → Open AviUtl Project File…**
(or dropping it on the timeline) builds a new project with every scene the file contains.
The same object translation runs on each scene, so built-in objects and effects arrive with
their parameters and script-backed objects run when the configured package carries their
script. See [AviUtl project files](../../developer/aup-project-files) for what is kept and
what is not.

An AviUtl2 project (`.aup2`) opens the same way through **File → Open AviUtl2 Project
File…**. Its text, figure, image, video and audio objects and the standard drawing
transform are translated, other filters stay disabled placeholders, and animation entries
from the configured package's `script.anm2` run through the script sandbox. See
[AviUtl2 project files](../../developer/aup2-project-files) for what is kept and what is
not.

## Save habits

- Save as soon as a project is created.
- Save before a large edit, package change, or export.
- Keep an additional copy before moving the project to another computer.
- Do not treat an exported video as a replacement for the project and sources.

## Missing media

A project can still open when referenced files are missing. Freya NLE reports
the missing items and provides a management dialog where each item can be
replaced with a compatible file.

<!-- Add screenshot: ![Missing media notification and replacement controls](/images/en/guide/projects-media/missing-media.webp) -->

Relink missing files, verify the timeline, and save the updated project.

After relinking, seek through every affected clip. A replacement file may have
a different duration, resolution, frame rate, or audio layout even when its file
type is compatible.
