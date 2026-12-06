# GDbash

A fast, single-file Bash Google Drive CLI file browser with a `ranger`-style two-pane `fzf` interface. Navigate folders with arrow keys, preview folder contents and file text live, multi-select with `Spacebar`, batch-download files (auto-exporting Google Docs, Sheets, and Slides), and upload local files straight into Google Drive.

```text
   __________  __               __  
  / ____/ __ \/ /_  ____ ______/ /_ 
 / / __/ / / / __ \/ __ `/ ___/ __ \
/ /_/ / /_/ / /_/ / /_/ (__  ) / / /
\____/_____/_.___/\__,_/____/_/ /_/ 
```

## Features

- **`ranger`-Style Two-Pane `fzf` Browser:** Navigate directories smoothly with arrow keys (`↑`/`↓` scroll, `→`/`Enter` open, `←` parent directory) and fuzzy-filter instantly.
- **Live Folder & File Previews:** Highlighting a folder previews its contents; highlighting a file or Google Doc displays metadata and a live plain-text preview.
- **`Spacebar` Multi-Select & Batch Actions:** Mark multiple items with `Space` (`toggle+down`) and batch-download (`Ctrl+D`) or batch-upload (`Ctrl+U`).
- **Auto-Export for Google Workspace Files:** Automatically exports Google Docs to `.pdf`, Google Sheets to `.xlsx`, and Google Slides to `.pptx` on download.
- **Built-In OAuth 2.0 + PKCE & Silent Token Refresh:** Authenticate once in your browser via `gdbash auth login` (storing credentials locally with `0600` permissions) with automatic token refresh.
- **Instant Folder Caching:** Caches folder listings in `/tmp` for instantaneous back-navigation (`Ctrl+R` forces a live refresh).

## Requirements

- **Required:** `bash` (4+), `curl`, `jq`, `fzf`, `python3`
- **Optional:** `figlet` (ASCII banner)

## Installation

```bash
git clone https://github.com/archee79/gdbash.git
cd gdbash
chmod +x gdbash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/gdbash" ~/.local/bin/gdbash
```

Ensure `~/.local/bin` is in your `$PATH`.

## Google Cloud Setup (One-Time)

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project (e.g., `GDbash`).
2. Enable the **Google Drive API** under **APIs & Services → Library**.
3. Configure the **OAuth consent screen** (**External**) and add your Gmail address under **Test users**.
4. Under **APIs & Services → Credentials**, create an **OAuth client ID** with application type **Desktop app** and copy your **Client ID** and **Client Secret**.

## Quickstart

1. **Authenticate with Google Drive:**
   ```bash
   gdbash auth login
   ```
   Paste your Client ID and Client Secret when prompted and approve access in your browser.

2. **Launch `GDbash`:**
   ```bash
   gdbash
   ```

## Controls & Commands

| Key / Command | Action |
| :--- | :--- |
| `gdbash` | Launch the interactive Google Drive browser |
| `gdbash auth login` | Run OAuth 2.0 browser login and save tokens |
| `gdbash auth logout` | Remove saved OAuth tokens from `~/.config/gdbash/tokens.json` |
| `↑` / `↓` | Move selection up or down |
| `→` or `Enter` | Open highlighted folder or download single file |
| `←` | Go back to parent folder |
| `Space` | Toggle multi-select on items |
| `Ctrl+D` | Download selected file(s) to `~/Downloads/GDbash` (override with `GDBASH_DOWNLOAD_DIR`) |
| `Ctrl+U` | Pick local file(s) with `fzf` and upload to the current Drive folder |
| `Ctrl+R` | Force-refresh current folder listing |

## License

MIT License

Copyright (c) 2026 archee79

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
