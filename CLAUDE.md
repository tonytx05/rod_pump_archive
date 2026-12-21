# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A public archive of rod pumping equipment documents: pumping unit catalogs, dimensional data, counterbalance data, and downhole pump catalogs and videos. It has no code, build, lint, or tests. The GitHub repo (`tonytx05/rod_pump_archive`) is public and the README invites outside contributions, so anything committed here is published.

## Layout

- `Pumping Units/<Manufacturer> [Model]/`: source documents (scans, PDFs, catalog images) for surface pumping units.
- `Rod Pumps/<Manufacturer>/`: downhole pump catalogs and videos (videos named `<YouTube title> [<video id>].mp4`).
- `Pumping Unit Database.csv`: the only structured data. One row per pumping unit, transcribed from the source documents above.
- `docs/`: GitHub Pages site (Jekyll, `jekyll-theme-cayman`). `index.md` is still a placeholder.
- `API Coupling.html`: a sheet exported from Soulver (API sucker rod coupling face-area tolerance calc). It's generated output, so don't hand-edit it.
- `Sam Gibbs.md`: note about the samgibbs.net domain.

## Pumping Unit Database.csv

- Columns: `ID, Manufacturer, Model, Geometry, Gearbox Rating (lb-in.), Structure Rating (lb), Maximum Stroke Length (in.), A, C, I, K, P, R1–R5, Structural Unbalance (lb)`.
- `A, C, I, K, P` are API linkage dimensions in inches. `R1`–`R5` are crank radii in inches for each crank hole, longest stroke first. Unused holes are `0`.
- Existing IDs mostly follow `<maker code><gearbox rating ÷ 1000>-<structure rating ÷ 100>-<max stroke>` (e.g., `AMC640-356-144`, `BC456-365-120`). The Lufkin row uses Lufkin's own designation (`LTC-2A-35`).
- Every value should trace to a source document in `Pumping Units/`. Don't add or "correct" a row without one, and check new rows against the scan (e.g., the AMCOT row comes from `Pumping Units/American AMCOT/scan002AmcotAPI.jpg`).
- The file uses CRLF line endings with no newline after the last row. Keep that format so diffs show only real changes.

## Large files

- Git LFS isn't set up (no `.gitattributes`), so binaries go straight into git history. Removed files stay in history, and `.git` is already several hundred MB.
- GitHub rejects any file over 100 MiB. The largest tracked video (`Don-Nan Manufacturing [LiiIJbsR26Q].mp4`) is about 99.7 MiB, just under the limit. Check sizes before adding videos or large PDFs.
- `.gitignore` only excludes `.DS_Store`.
