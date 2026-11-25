# File Formats & Extensions

Quillvibe saves work inside its own protected `QVBX` binary container using authenticated `AES-GCM` encryption, SHA-256 integrity sealing, Author Key verification, and active-content safety scanning (`schemas/quillvibe-extensions.schema.json`). Optional export passwords apply 150,000 PBKDF2 rounds locally so modified or wrongly decoded bytes remain unreadable and cannot be restored.

| Official Extension | Role | Double-Click Action (Desktop App) |
| :--- | :--- | :--- |
| **`.qv`** | **Quillvibe Book Workspace** | Main whole-book archive: manuscript, snapshots, Story Bible, Graph, cover wrap, Origin Key, and Copyright Seal. |
| **`.qvbible`** | **Story Bible DB** | Imports/merges shared Characters, Locations, Lore, and Custom Categories across books in a series. |
| **`.qvscene`** | **Standalone Scene** | Opens or shares one chapter scene, its annotations, proofread marks, and snapshots. |
| **`.qvstyle`** | **Typeset Preset** | Applies book trim size, typeface, drop caps, smart quotes, margins, and paper theme. |
| **`.qvext`** | **Extension Bundle** | Consent-gated external JSON plugin for proofreading rules, cleanup transforms, presets, and font packs. |

## Standard Publishing Exports

- **`.pdf`** — Self-contained trim-sized Print Interior PDF (Title page, Copyright/Credits/Origin/Copyright seals, Dedication, Contents, and paginated chapters) plus Print Typeset sheet printing.
- **`.epub`** — Reflowable EPUB 3 archive with embedded cover PNG, credits, and chapters.
- **`.md` / `.html` / `.txt`** — Portable Markdown, standalone HTML reading editions, and UTF-8 plain text.

## Legacy Archive Imports

Legacy `.quillvibe`, `.qvibe`, `.qvbook`, `.bookvibe`, `.bvibe`, `.bvbook`, `.bvbible`, `.bvscene`, and `.bvstyle` files are **not** registered for OS double-click opening. Open **Settings -> Publishing, Commercial & Migration -> Import Legacy Archive** to upgrade older files cleanly into `.qv`.
