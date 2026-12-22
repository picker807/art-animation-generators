# Art Animation Generators

A collection of standalone browser-based artwork animation tools developed for expressive visual storytelling. The applications use local artwork and export numbered PNG sequences for editing in DaVinci Resolve.

## Current versions

| Tool | File | Purpose | Status |
|---|---|---|---|
| Pigment Studio | [Pigment-Studio-012.html](Pigment-Studio-012.html) | Throw pigment onto the canvas and form the finished image | Production workflow tested |
| Acrylic Motion Studio | [Acrylic-Motion-Studio-004.html](Acrylic-Motion-Studio-004.html) | Interpolate selected movement regions or smudge/reform backgrounds | Production workflow tested |
| Charcoal Studio | [Charcoal-Studio-002.html](Charcoal-Studio-002.html) | Draw artwork progressively with cumulative charcoal strokes and an optional original-artwork handoff | Production candidate; user testing in progress |

These numbered files are the latest versions at the time of this repository snapshot. All earlier available HTML versions are preserved unmodified under `archive/`.

## Run locally

1. Download or clone the repository.
2. Open the desired HTML file directly in desktop Google Chrome.
3. Import artwork or use its built-in demonstration if available.
4. Adjust the controls and save a settings JSON where supported.
5. Export with the direct-to-folder method for longer or high-resolution PNG sequences. ZIP is useful for small tests.

No build/install step is required for the HTML apps. Do not run full exports from an embedded webpage preview: Chromium restricts directory-picker access in cross-origin frames. If direct folder selection is unavailable, open the standalone HTML file in Chrome.

## Video workflow

- Plan artwork and maintain consistent aspect ratio, preferably 16:9.
- Use 24 fps by default. If a generator supports 48/60 fps, use those settings for greater retiming flexibility and set the media's actual frame rate correctly in Resolve.
- Use the same output dimensions across generators.
- Import the consecutively numbered PNGs as a single image sequence in Resolve.
- Retiming, timing to music, and final compositing belong in Resolve.
- For image-to-image transitions, use each generator's original-artwork handoff to reach the intended source image. Check framing, background, color, and resolution match before cutting to the next clip.
- Save matching settings files with the artwork used for each shot. Settings do not necessarily contain source images.
- Store output sequences and large project media outside the repository to avoid inflating Git history.

## Tool details

### Pigment Studio 012
- Multiple varied pigment blobs, locally sampled colors, short travel distances, overlap order, particle texture, and configurable image handoff.
- Use direct folder export for larger PNG sequences.
- Earlier iterations remain in `archive/pigment/`.

### Acrylic Motion Studio 004
- Simple image interpolation for character movement; clay smudge for background or flashback changes.
- Multiple transition regions and preserving foreground elements are part of the existing workflow.
- `presets/acrylic-motion-settings.json` is a previously saved settings example; test it with your own source artwork.
- Earlier iterations remain in `archive/acrylic-motion/`.

### Charcoal Studio 002
- Real progressive charcoal deposition, contour/hatching direction, adjustable grain, pressure, shadow saturation, refinement, and independent drawing regions.
- Default regional completion is fully progressive.
- Original image handoff is optional, with adjustable duration and overlap.
- Includes two demonstrations, a portrait and a three-figure composition.
- Native output up to 3840 × 2160; the stroke plan is computed at 768 × 432, so native grain is finer but the plan itself does not acquire new image detail at higher resolution.
- Use “Export last 1 second” for quick test exports.
- Outstanding tests: actual full production-resolution exports and Resolve playback on the target Mac; complex wide shots may benefit from narrower brushes and highlight protection in future versions.
- The original Charcoal Studio 001 and six mechanics prototypes remain in `archive/charcoal/`.

## Future development

- Wide-shot presets and improved local brush-size/highlight protection for charcoal.
- Explore colored pastel deposition using the charcoal drawing engine; do not remove Pigment Studio while the workflows are still being evaluated.
- Preserve compatibility with numbered PNG outputs and the existing Resolve workflow.

## Repository maintenance

The initial commit records a recovered snapshot of the already-developed tools, not their original development commits. Historical versions are present as separate HTML files. Going forward, maintain changes using Git commits and optionally tags for approved versions. Keep current files at the top level and archived prototypes under the relevant folder.

This repository contains generated demonstration artwork embedded in the HTML files. A private repository is recommended unless the owner chooses to make the software and artwork public. No public license is assigned in this snapshot.
