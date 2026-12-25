# PlateOverBerth

[配布ZIPをダウンロード](./PlateOverBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Change the fewest shared overprint styles while preserving untargeted process plates.**

A black accent may erase the cyan plate beneath it in a CMYK label sheet. Enabling overprint can preserve that plate, but changing a shared style can unexpectedly change other labels. PlateOverBerth is a bounded, offline planning tool for explicitly described, opaque process-CMYK rectangles. It compares the whole before/after plate grid and ranks allowed style changes. It generates a new proof PDF and checks actual Ghostscript separations. It does not edit an existing PDF.

## Quick start

Planning needs Python 3.10+ (standard library only):

    python3 plate_over_berth.py examples/label-sheet.json my-plan.json

READY means the constraints can all be met by an allowed assignment; HOLD means none exists within the supplied choices and edit cap, or the target requirements conflict. A result includes all four plate cell grids, per-target mismatch counts, the chosen style vector, the weighted cost, the number of changed layer uses, the actual changed plate cells, and unlisted changes. The existing output is never overwritten.

Generate and verify an actual two-page proof (requires Ghostscript 10.05.1, Pillow and pypdf, installed locally):

    python3 pdf_export.py examples/label-sheet.json my-plan.json my-proof

my-proof must not exist. Before and After are pages 1 and 2. Each rectangle uses its explicit fill/stroke overprint graphics state and DeviceCMYK color. All four separation TIFFs and composite CMYK TIFF are checked at 72 and 144 dpi against the exact expected raster. A mismatching renderer or altered report, or a HOLD report, stops before the output directory is created. Open proof.pdf in a PDF viewer, but do not judge overprint from an ordinary RGB display preview. Inspect the process separation TIFFs: black pixels mean full ink, white means zero.

The included examples/user-export has the main proof and both native plate sets. examples/all-native.pdf is a synthetic calibration and scenario deck, not a finished print product. The two-page overview illustrates the main case with actual plate thumbnails.

## Schema and units
Use the six input examples as templates.

- schema: plate-over-berth-v1; name; size [width,height] in square cells (each 1–24). One cell is 4 PDF points. Rectangle [x,y,width,height], integer cells, bottom-left origin, positive size within page. Layer order is bottom to top. No stroke, transform, transparency, clip, text, image, antialiasing geometry or spot color.
- 1–10 styles, each with unique id, old mode, choices (1–2 distinct modes including old), integer weight 1–20 and locked Boolean. A locked style keeps old, even if the choices include an alternative. KO = overprint off; OP0 = overprint on with mode 0; OP1 = overprint on with mode 1. KO and OP0 have identical plate behavior in this specific binary DeviceCMYK model, but their PDF settings are distinct.
- 1–64 ordered layers, each unique id, rect, ink (exact four-character CMYK string, e.g. "1000" for full cyan and "0001" for full black), style referencing the named style. Each component is only 0 or 100%. OP1 paints nonzero channels and retains underlying zero channels. KO/OP0 paint/clear all four channels. Paper starts at zero.
- 1–64 targets, each unique id, rect, plate (C, M, Y or K), value (integer 0 or 1). Every cell in the rectangle must meet that plate requirement. Overlapping contradictory requirements are HOLD. Multiple identical targets are allowed, so summed target mismatch counts may double-count cells; changed_plate_cells is unique.
- preserve_unlisted: true retains the baseline on **every cell and channel not explicitly targeted**, including cells of other colors in targeted rectangles and unpainted regions. With false, collateral changes are permitted and still quantified. max_edits limits the number of changed styles (0..style count).
- Objective: minimize total weights of edited styles, then number of rectangle uses referencing an edited style, then total unique changed cell-plate entries, then the style-vector index order KO, OP0, OP1 in input order. No other color/geometry edits are allowed. Exhaustive search is at most 2^10 assignments.

The grid rows in the JSON report are bottom to top, columns left to right. See METHODS.md for the bitset model and independent reverse-painter oracle.

## Synthetic cases
- **label-sheet**: 22 target mismatches to zero; two shared settings change (cost 5, four layer uses), 698 untargeted cell-plates preserved.
- **shared-hold**: one black-accent style is also used over yellow; changing it also preserves five unapproved yellow cells. The global protection guard refuses the assignment.
- **relaxed-collateral**: the identical layout explicitly permits unlisted changes; 22 target mismatches to zero, with five additional changed yellow cells disclosed.
- **budget-hold**: a one-style cap cannot satisfy both requirements.
- **conflict-hold**: one plate cell is required to be both zero and one.
- **white-window**: OP1 with all-zero CMYK does not clear ink; switching to KO clears four magenta cells.

## Replay

    bash tests/verify_release.sh /tmp/plate-over-proof-new

The parent folder must exist and the specified destination must not. Python, Ghostscript, Pillow, pypdf and ReportLab required for the full replay. All example reports, independent enumeration, PDF stream audit, native separated raster data, and overview PDF reproduce. See VERIFICATION.md.

## Limits and difference
The model is deliberately narrow. It does not parse arbitrary PDF layers, identify objects, interpret ICC/DeviceN/spot colors, fractional tints, transparency/blending, trapping, registration, ink limits, halftones, paper profiles or final physical output. Process overprint is device-dependent; the verified contract is for the specified version and output device, not all printers or viewers. The protection policy concerns digital channel coverage, not color accuracy or press safety. This is distinct from TrapMosaic (registration offsets) and prior PDF trim/imposition tools: it changes shared overprint graphics states while checking whole-page process plate invariants. No novelty or patent assertion. MIT.

References: Adobe [PDF 1.7 Reference, §4.5.6](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.7old.pdf) and [Ghostscript 10.05.1 Output Devices / tiffsep](https://ghostscript.readthedocs.io/en/gs10.05.1/Devices.html). No network or paid API required at runtime.
