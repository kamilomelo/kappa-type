# Kappa Type

[![License: OFL 1.1](https://img.shields.io/badge/fonts-OFL%201.1-2d6a4f.svg)](./LICENSE)
[![Tooling: Apache 2.0](https://img.shields.io/badge/tooling-Apache%202.0-335c67.svg)](./LICENSE-APACHE)
[![Status: Five Frozen, One Alpha](https://img.shields.io/badge/status-five%20frozen%2C%20one%20alpha-264653.svg)](#family-status)
[![Build Model: UFO First](https://img.shields.io/badge/build-UFO%20first-b56576.svg)](#repository-layout)

Kappa Type is an upstream-informed, UFO-first type foundry repository for six active KM-X font families and one future in-house handwriting family.

The current state is intentionally conservative:
- upstreams inspected and licensed
- build pipelines working
- KM-owned naming adopted
- approved baseline builds frozen
- redesign deferred until explicitly requested

Active families:

- Kappa Text — long-form reading in books and articles.
- Kappa Page — printed letters, invoices, CVs, and other documents (alpha).
- Kappa Mark — corporate logo typography.
- Kappa Form — web pages and screen-based interface typography.
- Kappa Mono — code, terminals, snippets, and engineering documentation.
- Kappa Spin — venture and side-project logo typography.
- Kappa Hand — future handwriting-based family, not part of milestone 1 builds.

The first milestone is infrastructure first: license review, source import, renaming, build scripts, validation, proof generation, and freezing approved baseline builds before intentional redesign.

## At A Glance

| Family | Upstream | Canonical Source Shape | Current Baseline |
| --- | --- | --- | --- |
| `Kappa Text` | Readerly | binary-informed UFOs | frozen |
| `Kappa Page` | CMU Sans Serif 0.7.0 | binary-informed UFOs; original SFDs retained | alpha, review pending |
| `Kappa Mark` | ABeeZee | master UFOs + instances + designspace | frozen |
| `Kappa Form` | Open Sans | adopted master UFOs + tracked designspace | frozen |
| `Kappa Mono` | Commit Mono | binary-informed UFOs | frozen |
| `Kappa Spin` | Comfortaa | master UFOs + instances + designspace | frozen |

## Quick Start

On a fresh Arch Linux install, install Git, Python, pip and FontForge:

```bash
sudo pacman -S --needed git python python-pip fontforge
git clone https://github.com/kamilomelo/kappa-type.git
cd kappa-type
./scripts/bootstrap.sh
```

The published TTF/WOFF2 files in `fonts/` can be used without rebuilding.
For a **full** rebuild, also get the [Nerd Fonts FontPatcher
archive](https://github.com/ryanoasis/nerd-fonts/releases) (the script needs
its accompanying files), extract it locally, and point `NERD_FONT_PATCHER`
to its executable `font-patcher` before running:

```bash
NERD_FONT_PATCHER=/path/to/FontPatcher/font-patcher ./scripts/build.sh
```

`bootstrap.sh` installs the Python build dependencies only. `build.sh` builds
from the tracked KM UFOs; it does **not** clone upstream projects or replace
editable KM sources. A full `Kappa Mono` rebuild requires FontForge and the
Nerd Fonts `font-patcher` (`NERD_FONT_PATCHER` can point to it). If these tools
are unavailable, the already-published fonts in `fonts/` remain usable.

For a scoped Kappa Page build that does not touch frozen-family outputs:

```bash
bash scripts/build-kappa-page.sh
```

Primary outputs:
- desktop fonts: `TTF`
- web fonts: `WOFF2`
- proofs: `proofs/*.html`
- validation: `proofs/validation/*`

## Font Paths

Repository-relative font paths:

- `fonts/kappa-text/ttf/`
- `fonts/kappa-text/webfonts/`
- `fonts/kappa-page/ttf/`
- `fonts/kappa-page/webfonts/`
- `fonts/kappa-page/css/kappa-page.css`
- `fonts/kappa-mark/ttf/`
- `fonts/kappa-mark/webfonts/`
- `fonts/kappa-form/ttf/`
- `fonts/kappa-form/webfonts/`
- `fonts/kappa-mono/ttf/`
- `fonts/kappa-mono/webfonts/`
- `fonts/kappa-spin/ttf/`
- `fonts/kappa-spin/webfonts/`

Examples:

- `fonts/kappa-text/ttf/KappaText-Regular.ttf`
- `fonts/kappa-text/webfonts/KappaText-Regular.woff2`
- `fonts/kappa-page/ttf/KappaPage-Regular.ttf`
- `fonts/kappa-page/webfonts/KappaPage-Regular.woff2`
- `fonts/kappa-mark/ttf/KappaMark-Regular.ttf`
- `fonts/kappa-form/ttf/KappaForm-Regular.ttf`
- `fonts/kappa-mono/ttf/KappaMono-Regular.ttf`
- `fonts/kappa-spin/ttf/KappaSpin-Regular.ttf`

Public repository:

```txt
https://github.com/kamilomelo/kappa-type
```

If you want to embed or download directly from GitHub, use the raw file URL. For example:

```txt
https://raw.githubusercontent.com/kamilomelo/kappa-type/main/fonts/kappa-text/webfonts/KappaText-Regular.woff2
https://raw.githubusercontent.com/kamilomelo/kappa-type/main/fonts/kappa-mono/ttf/KappaMono-Regular.ttf
https://raw.githubusercontent.com/kamilomelo/kappa-type/main/fonts/kappa-page/ttf/KappaPage-Regular.ttf
```

If you want CDN-style usage, the equivalent jsDelivr URLs are:

```txt
https://cdn.jsdelivr.net/gh/kamilomelo/kappa-type@main/fonts/kappa-text/webfonts/KappaText-Regular.woff2
https://cdn.jsdelivr.net/gh/kamilomelo/kappa-type@main/fonts/kappa-mono/ttf/KappaMono-Regular.ttf
https://cdn.jsdelivr.net/gh/kamilomelo/kappa-type@main/fonts/kappa-page/webfonts/KappaPage-Regular.woff2
```

For CSS embedding inside another project, prefer the `webfonts/` `WOFF2` files.

### Use Kappa Page in another project

Download the `KappaPage-*.ttf` files from `fonts/kappa-page/ttf/` for desktop or
print/PDF work. For the web, either copy `fonts/kappa-page/css/kappa-page.css`
and the adjacent `webfonts/` directory into your project, or load the public
stylesheet directly:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/kamilomelo/kappa-type@main/fonts/kappa-page/css/kappa-page.css">
```

```css
body { font-family: 'Kappa Page', sans-serif; }
```

The stylesheet covers Regular, Italic, Bold, and Bold Italic. `@main` follows
the latest GitHub changes; replace `main` with a commit SHA to pin an exact
revision. **Kappa Page is a usable alpha, not a frozen or FontBakery-passing
baseline.** See `families/kappa-page/AUDIT.md` before depending on it for
critical print output. Keep the OFL and upstream notices when redistributing it.

## Upstreams

- Kappa Text: Readerly
- Kappa Page: CMU Sans Serif (Computer Modern Unicode 0.7.0, OFL 1.1)
- Kappa Mark: ABeeZee
- Kappa Form: Open Sans
- Kappa Mono: Commit Mono
- Kappa Spin: Comfortaa

## License

Kappa Type uses a split license model:

- fonts, font sources, font metadata, and webfonts are licensed under the [SIL Open Font License 1.1](./LICENSE)
- repository tooling, build scripts, validation scripts, proof scripts, generated CSS, docs, and automation are licensed under the [Apache License 2.0](./LICENSE-APACHE)
- upstream notices and provenance files are preserved under `licenses/<family>/`
- new KM-authored repository work is copyright 2026 Kamilo Melo

See [NOTICE.md](./NOTICE.md) for the exact scope.

## Repository Layout

```txt
upstream/   read-only upstream clones for provenance and updates
families/   per-family metadata, notes, and wrapper config
sources/    KM-owned source layer
  */upstream-import/  imported upstream source assets used today
  */ufo/              canonical UFO source layer, including masters and instances where available
  */designspace/      tracked designspace files for families normalized beyond raw imports
fonts/      generated TTF/WOFF2/CSS outputs, plus optional extras when justified
proofs/     generated HTML proofs and validation reports
references/ local private comparison notes and untracked design references
scripts/    repeatable bootstrap/import/build/rename/validation scripts
licenses/   copied upstream licenses, notices, and provenance notes
```

## Build Commands

```bash
./scripts/bootstrap.sh
./scripts/build.sh
```

`./scripts/build.sh` builds and validates the tracked KM sources. It patches
Kappa Mono with Nerd icons before generating its WOFF2; this requires the
external Nerd Fonts patcher and FontForge. To build Kappa Page alone without
touching other families, run `bash scripts/build-kappa-page.sh`.

### Optional upstream refresh (not part of a normal build)

`upstream/` is Git-ignored. The upstream reference/import scripts require
separately cloned upstream projects and their own build tools. Only run them
when deliberately refreshing upstream inputs: `scripts/sync-upstream-imports.sh`,
`scripts/build-upstream-reference.sh`, and `scripts/import-km-ufo.sh`. They can
replace source data and must **not** be used as a routine build. Preserve the
upstream licenses and notices during any refresh.

## Current Scope

- No glyph redesign yet.
- `upstream/` remains the source-of-truth reference for the chosen upstream repos.
- `sources/*/ufo` is the intended long-term canonical source layer for KM-maintained derivatives.
- Milestone-1 builds still use the highest-fidelity upstream assets currently available per family.
- This repo is upstream-informed, not upstream-bound: over time each family can diverge into an independent KM source.
- Tracked UFO imports exist for all six active families; Kappa Page remains a provisional alpha.
- `Kappa Mark` and `Kappa Spin` now also track master UFOs plus designspace files, not only flat instance imports.
- Primary desktop output format is `TTF`.
- Primary web output format is `WOFF2`.
- Other output formats are optional and should only exist when justified.
- The five established families have approved frozen baselines; Kappa Page does not yet.

## Family Status

- `Kappa Text`: Readerly-informed; upstream Readerly reference TTFs are built first, then imported into UFOs, then rebuilt as KM TTFs. The current baseline is frozen and Readerly-faithful. Future redesign direction is broadly "more Bookerly, less Readerly" through legally clean original work.
- `Kappa Page`: CMU Sans Serif-informed; four original SFDs and matching OTFs are retained, and four binary-informed UFOs produce static KM TTF/WOFF2 fonts. This is a rename-only alpha, not yet an approved or frozen baseline; see `families/kappa-page/NOTES.md`.
- `Kappa Mark`: ABeeZee-informed; Glyphs sources are normalized into master UFOs, instance UFOs, and designspace, then adopted as KM-owned canonical sources and rebuilt as KM TTFs. The current baseline is frozen.
- `Kappa Form`: Open Sans-informed; upstream non-condensed UFOs and designspaces are adopted into KM-owned naming, then rebuilt as KM TTFs from the adopted master UFOs. The current baseline is frozen.
- `Kappa Mono`: Commit Mono-informed; upstream assets are imported to UFOs, rebuilt as KM static TTFs, then Nerd-patched as the primary mono release for terminal use. No upstream-derived variable font ships from this repo. The current baseline is frozen and approved in Starship use.
- `Kappa Spin`: Comfortaa-informed; Glyphs sources are normalized into master UFOs, instance UFOs, and designspace, then adopted as KM-owned canonical sources and rebuilt as KM TTFs. The current baseline is frozen.

## Frozen Baselines

- `Kappa Text`: frozen baseline approved
- `Kappa Page`: alpha, proof and feature review pending
- `Kappa Mark`: frozen baseline approved
- `Kappa Form`: frozen baseline approved
- `Kappa Mono`: frozen baseline approved
- `Kappa Spin`: frozen baseline approved

Deferred redesign targets now live in:
- `families/kappa-text/REDESIGN.md`
- `families/kappa-mark/REDESIGN.md`
- `families/kappa-form/REDESIGN.md`
- `families/kappa-mono/REDESIGN.md`
- `families/kappa-spin/REDESIGN.md`

## GitHub Push Notes

- `upstream/` is intentionally ignored and not part of the public repo payload
- `tmp/` is ignored
- private design references must remain untracked under `references/`
- proprietary sample fonts must not be committed
- current branch tip is safe to publish

## Current Outputs

- built fonts under `fonts/`
- proof HTML under `proofs/`
- validation reports under `proofs/validation/`

## Known Issues

- `Comfortaa` Glyphs-to-UFO conversion emits a large number of missing kerning-class warnings through `glyphsLib`.
- `Readerly` and `Commit Mono` currently depend on binary-to-UFO import, so their KM UFOs should still be treated as provisional engineering sources until manually reviewed.
- `fontbakery` is best-effort and time-bounded in milestone 1 so it does not stall the whole build.
- `Kappa Page` is a new alpha, not one of the frozen baselines. See `families/kappa-page/AUDIT.md` for the scoped FontBakery result and manual print-review tasks.

## Notes

- Bookerly is not an upstream for `Kappa Text`; if used as a private visual reference, it must remain local and untracked.
- `Kappa MonoNoNe` remains documented in `AGENTS.md` as an older idea, but the current repo state treats Nerd-patched `Kappa Mono` as the primary mono release because that matches the approved terminal use case.
- Public contribution rules are summarized in [CONTRIBUTING.md](./CONTRIBUTING.md).
