# File Formats & Extensions

Every native Bookvibe file wraps UTF-8 JSON under `"magic": "BOOKVIBE_V1"` with public schemas documented in `schemas/bookvibe-extensions.schema.json`.

| Extension | Role |
| :--- | :--- |
| `.bookvibe` | Full book archive (manuscript, bible, graph, cover wrap, snapshots, public author seal) |
| `.bvibe` | Compact alias for `.bookvibe` |
| `.bvbook` | Portable manuscript package without worldbuilding DBs |
| `.bvbible` | Shareable Story Bible database (characters, places, lore, custom tabs) |
| `.bvscene` | Single scene draft with snapshots and proofreading marks |
| `.bvstyle` | Reusable trim size, font stack, margins, and paper theme preset |
| `.bvext` | Consent-gated external plugin JSON (rules, transforms, presets, font packs) |
