# Error Codes & Troubleshooting (`QV-101` – `QV-504`)

When an unexpected error occurs on the website or desktop app, Quillvibe displays an error dialog with a structured **`QV-xxx`** code, suggested fix, and a **Copy Error Report** button to email `quillvibe@jhonrey.com`.

You can also search all error codes live at [https://quillvibe.jhonrey.com/help](https://quillvibe.jhonrey.com/help).

| Code | Platform | What It Means & How to Fix |
| :--- | :--- | :--- |
| **`QV-101`** | Web & Desktop | Unsupported or legacy file extension. Import `.quillvibe`/`.bookvibe` via **Settings -> Publishing & Archive -> Import Legacy Archive**. |
| **`QV-102`** | Web & Desktop | Wrong password or damaged password-locked `.qv` file. Check Caps Lock and re-enter the exact password, or restore a clean backup. |
| **`QV-103`** | Web & Desktop | Integrity seal mismatch, altered Author Key, or unsafe script content detected. Request a fresh `.qv` export from the original author. |
| **`QV-104`** | Web & Desktop | File could not be read or parsed (missing payload, over 50 MB, or locked by OS). Confirm the file is readable and retry via `Ctrl+O`. |
| **`QV-201`** | Web & Desktop | Export or Print PDF failed. Confirm your collaborator role allows exports and your disk has free space. |
| **`QV-202`** | Web & Desktop | Image upload or background removal failed. Use PNG, JPEG, or WebP under 14 MB, tune the Edge tolerance slider, or click **Restore Original**. |
| **`QV-301` / `QV-303`** | Desktop | Desktop window creation, focus, tab tear-off, or window merge failed. Retry `Ctrl+Shift+N` or **Tabs Menu -> Combine All Windows Here**. |
| **`QV-302`** | Web & Desktop | Wi-Fi LAN PIN, Bluetooth, or Self-Hosted HTTPS sync failed. Verify same Wi-Fi network, 6-digit PIN, or HTTPS URL. |
| **`QV-401` / `QV-402`** | Web & Desktop | Book Cover Studio render or export failed (PNG/JPEG/SVG). Re-select a font in Settings or inspect layers in the Layers panel. |
| **`QV-403`** | Web & Desktop | Story Graph `.canvas` JSON import or export failed. Verify valid `nodes` and `edges` arrays in the `.canvas` file. |
| **`QV-501`** | Web | Browser local storage is full (often from large scene images). Click **Save** to download a `.qv` backup or use the desktop app. |
| **`QV-502` / `QV-503`** | Web & Desktop | Unexpected runtime or background task error. Click **Copy Error Report** and send it to `quillvibe@jhonrey.com`. |
| **`QV-504`** | Desktop | Operating system unrecognized publisher warning during install. Allow via OS prompt or use the web studio at `https://quillvibe.jhonrey.com/`. |
