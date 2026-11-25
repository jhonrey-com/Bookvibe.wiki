# File Formats, Extensions & Migration (`v2.3.0`)

Quillvibe stores native work in its protected `QVBX` binary container with authenticated `AES-GCM` encryption, SHA-256 integrity checks, Author Key verification, and active-content safety scanning (`schemas/quillvibe-extensions.schema.json`). Optional export passwords lock drafts locally so tampered or wrongly decoded bytes remain unreadable.

| Official Extension | Role | Double-Click Action (Desktop App) |
| :--- | :--- | :--- |
| **`.qv`** | **Quillvibe Book Workspace** | Complete book archive: manuscript, scene images, snapshots, Story Bible, Story Graph, cover wrap, Origin Key, and Copyright Seal. Opens in a new tab if Quillvibe is already open. |
| **`.qvbible`** | **Story Bible Database** | Merges shared Characters, Locations, Lore, and Custom Categories across sequels. |
| **`.qvscene`** | **Standalone Scene** | Opens or shares one chapter scene with its images, annotations, proofread marks, and snapshots. |
| **`.qvstyle`** | **Typeset Preset** | Applies book trim size, typeface, drop caps, smart quotes, margins, and paper theme. |
| **`.qvext`** | **Extension Bundle** | Consent-gated external JSON add-on for proofreading rules, cleanup transforms, presets, and font packs. |

## Publishing & Migration Exports

- **`.pdf`** — Trim-sized Print Interior PDF (title page, copyright/credits/seals, dedication, table of contents, and chapters).
- **`.epub`** — Reflowable EPUB 3 eBook with embedded cover PNG, credits, and chapters.
- **Migrate to Another Writing Tool** (**Settings -> Publishing & Archive**, web & desktop):
  - **Manuscript + Story Bible (`.md`)** — Clean open Markdown including characters, locations, and lore notes.
  - **Rich Text Document (`.rtf`)** — Standard `.rtf` document for external word processors.
  - **Open Portable Archive (`.json`)** — Unlocked structured JSON of every part, chapter, scene, and Story Bible note.

## Legacy Archive Imports

Older `.quillvibe`, `.qvibe`, `.qvbook`, `.bookvibe`, `.bvibe`, `.bvbook`, `.bvbible`, `.bvscene`, and `.bvstyle` files are not registered for OS double-click opening. Open **Settings -> Publishing & Archive -> Import Legacy Archive** to upgrade them into `.qv`.
