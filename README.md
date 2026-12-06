# codebash

A lightweight, single-file Bash terminal AI multiplexer. Select models through an interactive `fzf` menu, switch providers mid-conversation without losing context, and authenticate with OpenRouter via a `gh`-style browser OAuth flow.

```text
                  __     __               __  
  _________  ____/ /__  / /_  ____ ______/ /_ 
 / ___/ __ \/ __  / _ \/ __ \/ __ `/ ___/ __ \
/ /__/ /_/ / /_/ /  __/ /_/ / /_/ (__  ) / / /
\___/\____/\__,_/\___/_.___/\__,_/____/_/ /_/ 
```

## Features

* **Interactive `fzf` Model Picker:** Fuzzy-search models with live credential status indicators and a preview pane.
* **Unified Multi-Turn Memory:** Use `/switch` to jump between OpenRouter and Google Gemini mid-thread while keeping full conversation history.
* **`gh`-Style Browser OAuth:** Run `codebash auth login` to authenticate with OpenRouter in your browser and store credentials locally with `0600` permissions—no manual key copy-pasting required.
* **Zero Bloat:** Pure Bash + standard Unix CLI tools.

## Requirements

* **Required:** `bash` (4+), `curl`, `jq`, `fzf`
* **Optional:** `python3` (for `codebash auth login` local OAuth callback), `figlet` (ASCII header), `glow` (Markdown rendering)

## Installation

```bash
git clone https://github.com/archee79/codebash.git
cd codebash
chmod +x codebash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/codebash" ~/.local/bin/codebash
```

Ensure `~/.local/bin` is in your `$PATH`.

## Quickstart

1. **Authenticate with OpenRouter (browser OAuth):**
   ```bash
   codebash auth login
   ```
   *(For Google Gemini models, either export `GEMINI_API_KEY` or enter it when prompted on first selection.)*

2. **Launch the interactive chat:**
   ```bash
   codebash
   ```

## CLI & Slash Commands

| Command | Description |
| :--- | :--- |
| `codebash` | Launch the `fzf` model selector and start chatting |
| `codebash auth login` | Authenticate with OpenRouter via browser OAuth PKCE |
| `codebash auth status` | Check configured credentials |
| `codebash auth logout` | Remove saved credentials from `~/.config/codebash/keys.env` |
| `/switch` (or `/s`) | Switch AI models mid-conversation with context preserved |
| `/clear` | Reset current conversation memory |
| `/save` | Export the current session transcript to a timestamped `.md` file |
| `/quit` (or `/q`) | Exit `codebash` |

## License

MIT
