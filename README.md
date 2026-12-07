# codebash

A fast, single-file Bash terminal AI multiplexer for **OpenRouter** and **Google Gemini**. Select models through an interactive `fzf` menu, switch providers mid-conversation without losing context, stream responses live, attach files or `git diff`s, and fail over automatically if a model errors or hits rate limits.

```text
                   __     __               __  
  _________  ____/ /__  / /_  ____ ______/ /_ 
 / ___/ __ \/ __  / _ \/ __ \/ __ `/ ___/ __ \
/ /__/ /_/ / /_/ /  __/ /_/ / /_/ (__  ) / / /
\___/\____/\__,_/\___/_.___/\__,_/____/_/ /_/ 
```

## Features

- **Interactive `fzf` Model Picker:** Fuzzy-search models with live credential status indicators (`READY` / `SETUP`), a preview pane, and automatic prioritization of your last-picked model.
- **Live SSE Streaming:** Streams responses token-by-token from both OpenRouter and Google Gemini as they generate.
- **Automatic Fallback:** If the active model fails or hits a rate limit, `codebash` automatically tries the next ready model in your catalog while keeping your conversation thread intact.
- **Unified Multi-Turn Memory:** Use `/switch` (or `/s`) to jump between OpenRouter and Google Gemini mid-thread while preserving full session context.
- **Built-in Self-Updater (`codebash update`):** Pulls and installs the latest release directly from GitHub.
- **Guided Auth & Key Management:**
  - **`gh`-Style Browser OAuth for OpenRouter:** Run `codebash auth login openrouter` to authenticate in your browser and store credentials locally with `0600` permissions—no manual key copy-pasting required.
  - **Guided Google AI Studio Setup for Gemini:** Run `codebash auth login gemini` (or pick a Gemini model when unconfigured) to open `aistudio.google.com/api-keys` and save `GEMINI_API_KEY`.
- **Terminal Engineering Commands:** Attach files or `git diff`s (`/attach`), paste multi-line blocks (`/multi` or trailing `\`), update system prompts (`/sys`), and manage keys mid-session (`/key`).

## Requirements

- **Required:** `bash` (4+), `curl`, `jq`, `fzf`
- **Optional:** `python3` (for OpenRouter local OAuth callback), `glow` (Markdown rendering)

## Installation

### One-Line Install (`~/.local/bin`)

```bash
mkdir -p ~/.local/bin && curl -fsSL [https://raw.githubusercontent.com/archee79/codebash/main/codebash](https://raw.githubusercontent.com/archee79/codebash/main/codebash) -o ~/.local/bin/codebash && chmod +x ~/.local/bin/codebash
```

### Clone Repository

```bash
git clone [https://github.com/archee79/codebash.git](https://github.com/archee79/codebash.git)
cd codebash
chmod +x codebash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/codebash" ~/.local/bin/codebash
```

Ensure `~/.local/bin` is in your `$PATH`.

## Quickstart

1. **Authenticate with OpenRouter (browser OAuth):**
   ```bash
   codebash auth login openrouter
   ```
   For Google Gemini models, run `codebash auth login gemini`, export `GEMINI_API_KEY`, or set it up when prompted on first selection.

2. **Launch the interactive chat:**
   ```bash
   codebash
   ```

## CLI & Slash Commands

| Command | Description |
| :--- | :--- |
| `codebash` | Launch the `fzf` model selector and start chatting |
| `codebash update` | Update `codebash` to the latest version from GitHub |
| `codebash auth login [openrouter\|gemini]` | Authenticate with OpenRouter via browser OAuth PKCE or set up Gemini via Google AI Studio |
| `codebash auth status` | Check configured credentials |
| `codebash auth logout` | Remove saved credentials from `~/.config/codebash/keys.env` |
| `/switch` (or `/s`) | Switch AI models mid-conversation with context preserved |
| `/key [openrouter\|gemini\|status]` | View key status or set up/rotate API keys mid-session |
| `/multi` (or `/m`) | Enter multi-line input mode (send with `.` or `/end` on a new line; abort with `/cancel`) |
| `/attach <file\|diff>` | Attach a local file or current `git diff HEAD` to your prompt |
| `/sys [prompt\|clear]` | View, set, or clear the active system prompt |
| `/clear` | Reset current conversation memory |
| `/save` | Export the current session transcript to a timestamped `.md` file |
| `/quit` (or `/q`) | Exit `codebash` |

You can also end any single-line prompt with a trailing `\` to continue typing on the next line.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
