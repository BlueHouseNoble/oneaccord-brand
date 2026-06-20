# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

`oneaccord-brand` is a **brand asset repository** for OneAccord. It is *not* a
software project — there is no source code, build system, package manager, test
suite, or CI pipeline. It exists to version and distribute the official OneAccord
logo in the formats teams need (print, web, and editable source).

Treat it accordingly: changes here are almost always about adding, replacing, or
reorganizing design assets, not writing code.

## Repository contents

The repository currently holds a single logo in three formats:

| File | Type | Dimensions / Notes | Use for |
| --- | --- | --- | --- |
| `1accord_logo_official1.ai` | Adobe Illustrator (PDF-compatible, v1.5) | Editable vector source, ~1.2 MB | Editing the logo, generating new exports |
| `1accord_logo_official1.pdf` | PDF (v1.5, 1 page) | Vector, ~336 KB | Print, scalable placement in documents |
| `1accord_logo_official1.png` | PNG, RGBA, interlaced | 650 × 194, 8-bit, ~36 KB | Web, slides, raster placements |

All three are different exports of the **same** "official1" logo and should be
kept in sync — if the logo changes, all three formats should be regenerated
together from the `.ai` source.

## Conventions

- **Naming:** assets follow `1accord_logo_<variant>.<ext>`. Keep the same base
  name across formats so the `.ai`, `.pdf`, and `.png` for one logo stay grouped.
  When adding a new variant (e.g. a monochrome or stacked version), pick a clear
  variant suffix and provide the same set of formats.
- **Vector is the source of truth.** The `.ai` file is authoritative. Raster
  formats (`.png`) are derived exports — never edit the PNG by hand and call it
  canonical.
- **Binary files only.** These are large binaries; do not attempt to diff, parse,
  or text-edit them. Inspect with `file` / `du`, not `cat`.

## Working in this repo

- There is nothing to install, build, lint, or test. Do not invent build or test
  commands — if asked to "run tests" or "build", explain that this is an
  asset-only repository.
- Verifying an asset means checking it opens and looks correct in the appropriate
  tool (Illustrator / a PDF or image viewer), not running a program.
- Use `git` normally for adding/replacing files. Because assets are binary,
  prefer replacing whole files over trying to merge them.

## Git workflow

- Default branch: `main`.
- Make changes on a feature branch and push with `git push -u origin <branch>`.
- Write clear, descriptive commit messages (e.g. "Add stacked monochrome logo
  variant", "Replace official logo with updated 2026 mark").
- Do **not** open a pull request unless explicitly asked.

## If asked to do something out of scope

This repo has no application logic. If a request assumes code that isn't here
(features, APIs, build config), confirm with the user before scaffolding a new
project — they may have intended a different repository.
