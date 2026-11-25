# Quillvibe Release History & Roadmap

## Released Versions

- **`v2.2.0` (Current — Publisher `jhonrey.com`)**:
  - Consolidated whole-book format onto **`.qv`** (+ `.qvbible`, `.qvscene`, `.qvstyle`), moving older `.quillvibe`, `.qvibe`, `.qvbook`, and `.bookvibe` extensions to explicit Legacy Archive import.
  - Added separate **Origin Author & Device Key (`QVK-`/`QVD-`)** and **Work Copyright Ownership Seal (`QVC-`)**.
  - Enforced **Verified Multi-Device Co-Author Keys (`QVCA1.` / `QVCK-`)** requiring a signed token generated on a separate device.
  - Built native **`.pdf`** trim-sized interior PDF generation alongside fixed in-DOM `@media print` printing, desktop native Save dialogs, and an export loading indicator pill.
  - Upgraded Cover Studio with Z-index layer sorting, corner resize handles, inline Title/Subtitle/Author/Edition inputs, full shape/text properties, and top-anchored zoom scrolling; fixed Story Graph left/right midpoint port wiring; added global `Ctrl+Z` / `Ctrl+Y` undo/redo; made word spellcheck opt-in (off by default); added maximized first launch + Welcome screen desktop controls; added movable, collapsible Immersive HUD with top-edge hover dropdown strip; signed Windows builds under `CN=jhonrey.com`.
- **`v2.0.0` – `v2.1.0`**:
  - Rebrand from Bookvibe to Quillvibe (`quillvibe.jhonrey.com`), protected binary `QVBX` codec, Ivory Light default theme, Basic / Intermediate / Advanced Workspace Tool Levels, `/course` Academy page, Cover Studio layers & snap guides, right-click proofreading menus, Self-Hosted HTTPS sync, and transparent boxless icon assets.

---

## Upcoming Priorities

- Automated Homebrew Cask and Winget manifest checks tied directly to release tags.
- Extended `.qvbible` multi-book timeline continuity auditing across book series.
- Additional interior typesetting ornaments, endnotes support, and CMYK print preflight checks.
