# Quillvibe Release History & Roadmap

## Released Versions

- **`v2.3.0` (Current — Publisher `jhonrey.com`)**:
  - Added dedicated, SEO-discoverable **`/help`** & **`/faq`** Center with advanced search, real screenshots (also shown in `/course`), and global **`QV-101`–`QV-504`** error dialogs with copyable reports for `quillvibe@jhonrey.com`.
  - Added **Book Manuscript Image Studio** (drag-and-drop or insert images inside scenes, automatic prose text wrap across 5 layout modes, Snap-to-Grid & magnetic alignment guides, offline Background Remover with tolerance slider & Restore Original, and mobile touch support).
  - Fixed `.qvscene` startup `classList` crash, added single-instance OS file-open forwarding into a new desktop tab, replaced HTML5 tab dragging with pointer-driven tab reordering / tear-off / window combining, and fixed New Tab blank book duplication & opening Course/Help directly in New Tab.
  - Geometrically centered the top navigation bar, expanded favicon & nav logo artwork, removed the redundant standalone Course button from the top bar, added **Match Device (System)** theme and **Smooth Animations** toggle, locked small mobile screens cleanly to Focused layout (hiding bottom `Workspace:` pill), routed web root to `/write` (returning) or `/start` (new), added **Type-to-Confirm Book Deletion**, and added **Migrate to Another Writing Tool** exports (`.md`, `.rtf`, `.json`).
- **`v2.2.1` – `v2.2.3`**:
  - Renamed workspace presets to **Workspace Layout** (**Focused / Editorial / Full Studio**), removed single-item Liquid Glass mode selector in Focused editor, fixed async multi-window desktop spawning, added stacked desktop book tabs, empty **New Tab** book picker, conflict-safe live multi-window sync with alert dialog, and static course-focused SEO (`course/index.html`, `robots.txt`, `sitemap.xml`).
- **`v2.2.0`**:
  - Consolidated whole-book format onto **`.qv`** (+ `.qvbible`, `.qvscene`, `.qvstyle`), separated **Origin Author & Device Key (`QVK-`/`QVD-`)** from **Work Copyright Seal (`QVC-`)**, added **Verified Multi-Device Co-Author tokens (`QVCA1.`)**, native Print Interior **`.pdf`** export, global `Ctrl+Z` / `Ctrl+Y` undo/redo, Cover Studio & Story Graph fixes, and Windows Authenticode signing under `CN=jhonrey.com`.
- **`v2.0.0` – `v2.1.0`**:
  - Rebrand to Quillvibe (`quillvibe.jhonrey.com`), protected binary `QVBX` container, Ivory Light default theme, `/course` Academy, Cover Studio layers, right-click proofreading marks, and Self-Hosted HTTPS sync.

---

## Upcoming Priorities

- Automated Homebrew Cask and Winget manifest checks tied to release tags.
- Extended `.qvbible` multi-book timeline continuity checks across series.
- Additional interior typesetting ornaments, endnotes, and print preflight checks.
