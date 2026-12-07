# GDbash

A fast, keyboard-driven, `ranger`-style Google Drive CLI file browser written in Bash. Built on `fzf`, `curl`, and `jq` with OAuth 2.0 + PKCE authentication, live two-pane previews, and a built-in self-updater.

    __________  __               __  
   / ____/ __ \/ /_  ____ ______/ /_ 
  / / __/ / / / __ \/ __ `/ ___/ __ \
 / /_/ / /_/ / /_/ / /_/ (__  ) / / /
 \____/_____/_.___/\__,_/____/_/ /_/ 

## Features

* **`ranger`-Style Navigation:** Browse folders smoothly with arrow keys (`↑`, `↓`, `←`, `→`) and `Enter`—no vim keybindings required.
* **Two-Pane Live Preview:** View folder contents, file metadata (size, modified date, owner), live plain-text exports of Google Docs, and content snippets for text/JSON/XML files right inside the terminal.
* **Batch Selection & Downloads (`Ctrl+D`):** Mark multiple files with `Space` and download them in bulk. Automatically exports Google Workspace files:
  * Google Docs → `.pdf`
  * Google Sheets → `.xlsx`
  * Google Slides → `.pptx`
* **Two-Step Subfolder Uploads (`Ctrl+U`):**
  1. **Local `ranger`-style file picker:** Navigate local directories with `←`/`→` and mark multiple files with `Space`.
  2. **Google Drive destination picker:** Choose the `[Current]` open folder, `/ (My Drive)`, or any subfolder in your Drive before uploading.
* **Folder & File Management:** Create new folders inside the active directory (`Ctrl+N`) and move single or multi-selected files and folders to Google Drive Trash (`Ctrl+X`) with confirmation.
* **Global Google Drive Search (`Ctrl+S`):** Search across your entire Drive by name, preview matches, download files, or jump straight into a matching folder.
* **Fast Session Caching:** Directory listings are cached per session in `/tmp` for instant back-and-forth navigation, with on-demand refresh (`Ctrl+R`).
* **Built-in Self-Updater (`gdbash update`):** Pulls and installs the latest release directly from GitHub.
* **Secure OAuth 2.0 + PKCE:** Authenticates locally via a temporary loopback HTTP listener with automatic token refresh.

---

## Prerequisites

Ensure the following tools are installed on your system:

* `bash` (4.0+)
* `curl`
* `jq`
* `fzf`
* `python3` (used for the one-time OAuth loopback callback)
* `figlet` *(optional, for the ASCII slant banner)*

### Quick Install

**Debian / Ubuntu:**

    sudo apt update && sudo apt install -y curl jq fzf python3 figlet

**macOS (Homebrew):**

    brew install curl jq fzf python figlet

**Arch Linux:**

    sudo pacman -S curl jq fzf python figlet

---

## Installation

1. Clone the repository and make the script executable:

       git clone https://github.com/archee79/gdbash.git
       cd gdbash
       chmod +x gdbash

2. *(Optional)* Move or symlink `gdbash` into your `$PATH`:

       sudo ln -s "$(pwd)/gdbash" /usr/local/bin/gdbash

---

## Google Cloud OAuth Setup (One-Time)

1. Open the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create or select a project and enable the **Google Drive API**.
3. Go to **Credentials → Create Credentials → OAuth client ID**.
4. Choose **Desktop app** as the Application type and copy your **Client ID** and **Client Secret**.
5. Run `gdbash` for the first time—it will prompt you for your Client ID and Client Secret, save them with `600` permissions to `~/.config/gdbash/credentials.env`, and open your browser to authorize access.

---

## Usage

Launch the browser:

    ./gdbash

### CLI Commands

| Command | Description |
| :--- | :--- |
| `gdbash` | Launch the interactive Google Drive file browser |
| `gdbash update` | Update `gdbash` to the latest version from GitHub |
| `gdbash auth login` | Re-run OAuth 2.0 browser authentication |
| `gdbash auth logout` | Remove saved tokens (`~/.config/gdbash/tokens.json`) |
| `gdbash --help` | Display usage info and download directory path |

### Keybindings

#### Google Drive Browser

| Key | Action |
| :--- | :--- |
| `↑` / `↓` | Move selection up or down |
| `→` or `Enter` | Open highlighted folder (or download single highlighted file) |
| `←` | Go back to parent folder (`../`) |
| `Space` | Toggle multi-select on files and folders |
| `Ctrl+D` | Download / export all selected files |
| `Ctrl+U` | Launch two-step local file & Drive subfolder uploader |
| `Ctrl+N` | Create a new folder in the current Drive directory |
| `Ctrl+X` | Move selected file(s) or folder(s) to Google Drive Trash |
| `Ctrl+S` | Global search across Google Drive |
| `Ctrl+R` | Force refresh current folder cache |
| `Esc` / `Ctrl+C` | Quit `GDbash` |

#### Local File Upload Picker (`Ctrl+U`)

| Key | Action |
| :--- | :--- |
| `←` / `→` | Navigate up (`../`) or enter local directories |
| `Space` | Mark / unmark multiple local files |
| `Enter` | Confirm selected local files and choose destination Drive folder |
| `Esc` | Cancel upload |

---

## Configuration & Storage

* **Credentials:** `~/.config/gdbash/credentials.env` (`chmod 600`)
* **OAuth Tokens:** `~/.config/gdbash/tokens.json` (`chmod 600`)
* **Default Download Directory:** `~/Downloads/GDbash` (override by setting `export GDBASH_DOWNLOAD_DIR="/your/path"`)
* **Session Cache:** Temporary `/tmp/gdbash_run.*` directory automatically cleaned up on exit.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

LICENSE (Copy-Pasteable)
Plaintext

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
