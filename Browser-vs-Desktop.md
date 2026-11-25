# Browser Edition vs. Desktop Installers (`v3.0.0`)

Core writing, Manuscript Image Studio (text wrap, snap-to-grid, offline background remover), proofreading, Offline Book Cover Studio (8-point handles, grouping, `PNG 1x/2x/3x` / `JPEG` / `SVG`), Dual-Mode Story Graph (`Storyboard` + `Force Graph` + `.canvas`), Print `.pdf` / `.epub` export, Migrate-Out exports (`.md`, `.rtf`, `.json`), Origin Keys, Work Copyright Seals, Verified Co-Author tokens, `/course`, `/help`, and protected `.qv` files run on both web and desktop:

| Feature | Website Version (`https://quillvibe.jhonrey.com/`) | Desktop App (Windows / macOS / Linux) |
| :--- | :--- | :--- |
| **Account Required** | None | None |
| **Installer Warning** | None (opens immediately in browser) | OS may prompt because Quillvibe is a new open-source app without a paid commercial store certificate (Windows signed under `CN=jhonrey.com`) |
| **Start Routing** | New visitors -> `/start`; returning writers -> `/write` | Opens maximized with Minimize / Maximize / Close controls on Splash & Window bar |
| **Mobile Screens (`<= 768px`)** | Locks cleanly to **Focused** layout and hides bottom `Workspace:` pill; touch image controls active | Desktop viewports |
| **Storage** | Browser local storage + `.qv` download backups | Automatic saving to disk + native OS Save dialogs |
| **Book Tabs & Multi-Window** | Browser tabs (`/course` and `/help` open in new browser tabs) | Stacked top book tab bar, empty **New Tab** picker, pointer tab drag-and-drop reorder / tear-off / combine windows, live multi-window book sync |
| **Double-Click `.qv` Open** | Open File / Drag-and-Drop | Registers `.qv`, `.qvbible`, `.qvscene`, `.qvstyle`; double-clicking while open opens the file in a new tab |
| **Immersive Fullscreen (`F11`)** | Zen Focus (`Ctrl+Shift+F`) | Native `F11` Fullscreen with movable, collapsible HUD + top-edge mouse hover bar |
| **Same-Wi-Fi PIN & Bluetooth Sync** | Peer `.qv` merge & Self-Hosted HTTPS Sync | Built-in local Wi-Fi PIN sync + OS Bluetooth transfer |

> **Tip for Browser Users:** Click **Save** to download a `.qv` copy to your device whenever you finish writing so clearing browser site data never loses a chapter.
