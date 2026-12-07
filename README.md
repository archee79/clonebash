# clonebash

A fast, keyboard-driven, `ranger`-style Google Drive CLI file browser written in Bash. Built on `fzf`, `curl`, and `jq` with OAuth 2.0 + PKCE authentication, live two-pane previews, and a built-in self-updater.

```text
       __                 __               __  
  ____/ /___  ____  ___  / /_  ____ ______/ /_ 
 / __/ / __ \/ __ \/ _ \/ __ \/ __ `/ ___/ __ \
/ /_/ / /_/ / / / /  __/ /_/ / /_/ (__  ) / / /
\__/_/\____/_/ /_/\___/_.___/\__,_/____/_/ /_/ 
```

---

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
* **Built-in Self-Updater (`clonebash update`):** Pulls and installs the latest release directly from GitHub.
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

```bash
sudo apt update && sudo apt install -y curl jq fzf python3 figlet
```

**macOS (Homebrew):**

```bash
brew install curl jq fzf python figlet
```

**Arch Linux:**

```bash
sudo pacman -S curl jq fzf python figlet
```

---

## Installation

### One-Line Install (`~/.local/bin`)

```bash
mkdir -p ~/.local/bin && curl -fsSL [https://raw.githubusercontent.com/archee79/clonebash/main/clonebash](https://raw.githubusercontent.com/archee79/clonebash/main/clonebash) -o ~/.local/bin/clonebash && chmod +x ~/.local/bin/clonebash
```

### Clone Repository

1. Clone the repository and make the script executable:

```bash
git clone [https://github.com/archee79/clonebash.git](https://github.com/archee79/clonebash.git)
cd clonebash
chmod +x clonebash
```

2. *(Optional)* Move or symlink `clonebash` into your `$PATH`:

```bash
sudo ln -s "$(pwd)/clonebash" /usr/local/bin/clonebash
```

---

## Google Cloud OAuth Setup (One-Time)

1. Open the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create or select a project and enable the **Google Drive API**.
3. Go to **Credentials → Create Credentials → OAuth client ID**.
4. Choose **Desktop app** as the Application type and copy your **Client ID** and **Client Secret**.
5. Run `clonebash` for the first time—it will prompt you for your Client ID and Client Secret, save them with `600` permissions to `~/.config/clonebash/credentials.env`, and open your browser to authorize access.

---

## Usage

Launch the browser:

```bash
clonebash
```

### CLI Commands

| Command | Description |
| :--- | :--- |
| `clonebash` | Launch the interactive Google Drive file browser |
| `clonebash update` | Update `clonebash` to the latest version from GitHub |
| `clonebash auth login` | Re-run OAuth 2.0 browser authentication |
| `clonebash auth logout` | Remove saved tokens (`~/.config/clonebash/tokens.json`) |
| `clonebash --help` | Display usage info and download directory path |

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
| `Esc` / `Ctrl+C` | Quit `clonebash` |

#### Local File Upload Picker (`Ctrl+U`)

| Key | Action |
| :--- | :--- |
| `←` / `→` | Navigate up (`../`) or enter local directories |
| `Space` | Mark / unmark multiple local files |
| `Enter` | Confirm selected local files and choose destination Drive folder |
| `Esc` | Cancel upload |

---

## Configuration & Storage

* **Credentials:** `~/.config/clonebash/credentials.env` (`chmod 600`)
* **OAuth Tokens:** `~/.config/clonebash/tokens.json` (`chmod 600`)
* **Default Download Directory:** `~/Downloads/clonebash` (override by setting `export CLONEBASH_DOWNLOAD_DIR="/your/path"`)
* **Session Cache:** Temporary `/tmp/clonebash_run.*` directory automatically cleaned up on exit.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
