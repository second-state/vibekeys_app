---
name: vibekeys
description: Control VibeKeys MAX BLE keyboard - install, configure keymaps, ASR, and WiFi
---

# VibeKeys Controller

Control the VibeKeys MAX BLE keyboard device from Claude Code. Use this skill to install the CLI, configure key mappings, configure ASR/WiFi settings, and send text to the keyboard display.

## Prerequisites

The `vibekeys` binary must be installed and the VibeKeys MAX device must be powered on and within Bluetooth range.

### One-line installer

```bash
curl -sSfL https://raw.githubusercontent.com/second-state/vibekeys_app/main/install.sh | bash
```

Installs the binary, offers to install the plugins, and sets up `vibekeys update` for in-place upgrades. Already installed? Just run `vibekeys update`.

### Download from GitHub Releases

Download the prebuilt binary for your platform from [Releases](https://github.com/second-state/vibekeys_app/releases). Linux builds are static musl binaries (x64 and arm64).

**Linux (x64):**
```bash
wget https://github.com/second-state/vibekeys_app/releases/latest/download/vibekeys-linux-x64
chmod +x vibekeys-linux-x64
sudo mv vibekeys-linux-x64 /usr/local/bin/vibekeys
```

**Linux (arm64):**
```bash
wget https://github.com/second-state/vibekeys_app/releases/latest/download/vibekeys-linux-arm64
chmod +x vibekeys-linux-arm64
sudo mv vibekeys-linux-arm64 /usr/local/bin/vibekeys
```

**macOS (Apple Silicon):** On Intel Macs, replace `macos-arm64` with `macos-x64` in all three commands.
```bash
wget https://github.com/second-state/vibekeys_app/releases/latest/download/vibekeys-macos-arm64
chmod +x vibekeys-macos-arm64
sudo mv vibekeys-macos-arm64 /usr/local/bin/vibekeys
```

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://github.com/second-state/vibekeys_app/releases/latest/download/vibekeys-windows-x64.exe" -OutFile "vibekeys.exe"
# Add to PATH or move to a directory in PATH
```

### Install from source

```bash
# Install dependencies (Linux)
sudo apt-get install libudev-dev libdbus-1-dev pkg-config

# Build
cargo build --release

# The binary will be at target/release/vibekeys
```

## Commands

### Server Mode

VibeKeys runs as a background server. Commands automatically start the server if it's not running:

```bash
# Explicitly start the server
vibekeys start

# Stop the server
vibekeys stop
```

The server exits on its own when the BLE link drops. After 20 idle minutes
it shuts down too, but only if the keyboard is disconnected at that point —
while the keyboard stays connected, the server stays resident. The next
command restarts it.

### Jump script (focus jump)

The keyboard can ask the host to focus a window/pane (`--herdr-agent`,
`--pid`). The host side needs the jump script; install it with:

```bash
vibekeys install-script        # installs to ~/.vibekeys/scripts/jump
```

Lookup order: `$VIBEKEYS_JUMP_SCRIPT` → `~/.vibekeys/scripts/jump` (user
override) → the plugin's bundled copy. If the log says
`jump script not found (checked: …)`, the checked paths and reasons are
listed right there — run `install-script` or fix `$VIBEKEYS_JUMP_SCRIPT`.

### Send text to keyboard display

Display a text message on the VibeKeys MAX screen:

```bash
vibekeys send "Hello World"
```

The server connects via BLE and stays running for subsequent commands.

### Send a multi-session status (debugging)

Send a structured session event (sid + project + status, no text) for the
keyboard's multi-session list:

```bash
# vibekeys session <sid> <status>
vibekeys session abcd1234 tool
```

(Use `vibekeys notify "text"` or `vibekeys send "text"` for plain text messages.)

Valid statuses: `work`, `tool`, `post`, `perm`, `note`, `done`, `err`, `end`
(`end` removes the session from the display). The project name is taken from
the current working directory.

### Configure key mapping

Map a physical key to a keyboard shortcut or text macro:

```bash
vibekeys keymap <KEY> <BINDING>
```

Each call configures one key. The device merges it into the existing keymap.

### Keymap profiles (switch between Claude Code, Codex & Cursor)

Apply a predefined set of keymaps in one command:

```bash
vibekeys profile <NAME>
```

Available profiles:

| Profile | Bindings |
|---------|----------|
| `claude` | Restores the Claude defaults: `CUSTOM`→`/compact`+Enter, `YOLO`→Shift+Tab (allow all edits), `ACCEPT`→Enter |
| `codex` | `CUSTOM` → types `/review` + Enter (one-key code review); `YOLO` → types `y` (approve); `ACCEPT` → Enter |
| `cursor` | `ACCEPT` → Cmd+Enter on macOS / Ctrl+Enter elsewhere (accept all changes, or force-send); `CUSTOM` → Cmd/Ctrl+Shift+Backspace (stop generation, or reject all changes); `YOLO` → Shift+Tab (rotate Agent modes) |

```bash
# Set up the keyboard for use with Codex
vibekeys profile codex

# Switch back to Claude Code (restores the defaults)
vibekeys profile claude
```

On success, a confirmation is printed to the terminal and pushed to the keyboard display (e.g. `✨ You're with Codex now` / `✨ You're with Claude Code now`). The message only appears after every binding is confirmed applied; if a binding fails to send, an error is shown instead.

A profile only touches the keys it defines; the device merges them into the existing keymap. Every profile sets the same three keys (`CUSTOM`, `YOLO` and `ACCEPT`), so switching back and forth is a clean round-trip and no other keys are affected. The `codex` profile is equivalent to:

```bash
vibekeys keymap CUSTOM '"/review\n"'   # /review one-key code review
vibekeys keymap YOLO   '"y"'           # approve
vibekeys keymap ACCEPT Enter
```

### ASR Configuration

Configure the ASR (Automatic Speech Recognition) service for voice features:

```bash
# Interactive mode - prompts for provider selection and API key
vibekeys asr-config

# Direct configuration
vibekeys asr-config --uri <URI> --api-key <KEY> --model <MODEL>
```

**Supported providers (affects default URI and model):**
- `openai` - OpenAI Whisper (default: `https://api.openai.com/v1/audio/transcriptions`, `whisper-1`)
- `bytefuture` - ByteFuture Groq Whisper (default: `groq/whisper-large-v3`)
- `groq` - Groq Whisper (default: `whisper-large-vurbo`)
- `glm` - GLM (智谱) ASR (default: `glm-asr-2512`)
- `custom` - Custom ASR endpoint (URI and model required)

**Note:** The `platform` field sent to the device is always `"whisper"`. The provider only affects default URI and model values.

**Examples:**
```bash
# Interactive mode (recommended - select provider with pre-configured defaults)
vibekeys asr-config

# Direct configuration with URI and API key
vibekeys asr-config --uri "https://api.groq.com/openai/v1/audio/transcriptions" --api-key gsk_xxxx --model whisper-large-vurbo

# Direct configuration with API key only (uses defaults)
vibekeys asr-config --api-key sk-xxxx
```

### WiFi Configuration

Configure WiFi settings for the device:

```bash
# Interactive mode - prompts for SSID and password
vibekeys wifi-config

# Direct configuration
vibekeys wifi-config <SSID> --pass <PASSWORD>

# Open network (no password)
vibekeys wifi-config MyNetwork
```

**Examples:**
```bash
# Interactive mode
vibekeys wifi-config

# Configure with password
vibekeys wifi-config "MyWiFi-5G" --pass "mypassword"

# Configure open network
vibekeys wifi-config "PublicWiFi"
```

### Hook Mode (for Claude Code / Codex integration)

Reads hook JSON events from stdin, extracts the session id, workspace name, and status,
and forwards a structured multi-session event to the keyboard. To install the hooks,
copy `vibekeys_plugin/hooks/hooks.json` (Claude Code) or `codex-hooks.json` (Codex)
into the respective settings, or add the events below to `.claude/settings.json`.

```bash
# For Claude Code (alias: hook)
vibekeys claude

# For Codex
vibekeys codex
```

Events handled: UserPromptSubmit, SessionStart, PreToolUse, PostToolUse, Stop,
Notification (only `permission_prompt` / `idle_prompt`), PermissionRequest (Codex),
SubagentStop (Codex), StopFailure.

## Supported Keys

| Key | Description |
|-----|-------------|
| `MIC` | Microphone key |
| `CUSTOM` | Custom key |
| `ESC` | Escape key |
| `NEXT` | Next key |
| `BACKSPACE` | Backspace key |
| `YOLO` | Yolo key |
| `ACCEPT` | Accept key |
| `ROTATE` | Rotate key |

Note: `YOLO` is an alias for the SWITCH key.

## Binding Formats

### Combo (keyboard shortcut)

```bash
# Single key (letter, digit, or special key name)
vibekeys keymap ESC A
vibekeys keymap NEXT 1
vibekeys keymap CUSTOM Enter
vibekeys keymap MIC Space

# With modifiers
vibekeys keymap ESC Ctrl+C
vibekeys keymap CUSTOM Alt+Tab
vibekeys keymap NEXT Ctrl+Shift+P
vibekeys keymap ROTATE Option+Cmd+Space
```

Special key names: `Enter`, `Return`, `Space`, `Tab`, `Escape`, `Esc`, `Backspace`, `Delete`, `Insert`, `Home`, `End`, `PageUp`, `PageDown`, `Up`, `Down`, `Left`, `Right`, `F1`-`F12`, `Plus`, `Minus`, `Equal`, `Semicolon`, `Quote`, `Backquote`, `Backslash`, `Comma`, `Period`, `Slash`, `BracketLeft`, `BracketRight`, `Ctrl`, `Shift`, `Alt`, `Option`, `GUI`, `Win`, `Meta`, `Cmd`, `Command`

Supported modifiers: `Ctrl`, `Alt`, `Option`, `Shift`, `Meta`, `Win`, `Cmd` (`Win`/`Cmd` → `Meta`, `Option` → `Alt`)

### Text macro

Text that gets typed when the key is pressed. Use quotes to explicitly specify:

```bash
vibekeys keymap MIC '"I am using Claude Code"'
vibekeys keymap CUSTOM '"hello world"'
```

### Binding resolution

1. Quoted string (`"..."` or `'...'`) → text macro
2. Known key name (case-insensitive) → combo
3. Single letter or digit → combo
4. `+` separated with valid modifiers → combo (e.g., `Ctrl+c`, `Alt+Tab`)
5. Anything else → text macro

Note: Modifiers and key names are case-insensitive. `Ctrl+c`, `ctrl+C`, and `CTRL+C` all work.

## Examples

When the user asks to set up key bindings, run the appropriate commands:

```
# User: "Map ESC to Ctrl+C"
vibekeys keymap ESC Ctrl+C

# User: "Make MIC type 'I am using Claude Code'"
vibekeys keymap MIC '"I am using Claude Code"'

# User: "Show 'working' on the keyboard"
vibekeys send "working"

# User: "Map NEXT to open command palette"
vibekeys keymap NEXT Ctrl+Shift+P

# User: "Map ROTATE to Cmd+Space (Mac Spotlight)"
vibekeys keymap ROTATE Cmd+Space

# User: "Map CUSTOM to Option+Tab"
vibekeys keymap CUSTOM Option+Tab

# User: "Map ACCEPT to F5"
vibekeys keymap ACCEPT F5

# User: "Configure ASR with Groq"
vibekeys asr-config

# User: "Configure WiFi"
vibekeys wifi-config
```

## HTTP API

When the server is running, you can also use HTTP endpoints:

```bash
# Send text
curl -X POST http://127.0.0.1:42837/send -d "Hello"

# Configure keymap
curl -X POST http://127.0.0.1:42837/keymap -d '{"KEY":"value"}'

# Configure ASR
curl -X POST http://127.0.0.1:42837/asr-config -d '{
  "platform": "whisper",
  "uri": "https://api.openai.com/v1/audio/transcriptions",
  "api_key": "sk-xxxx",
  "model": "whisper-1"
}'

# Configure WiFi
curl -X POST http://127.0.0.1:42837/wifi-config -d '{
  "ssid": "MyWiFi",
  "pass": "password"
}'
```

## ASR Result Handling

When the device sends ASR transcription results via BLE notifications:
- The text is automatically copied to your clipboard
- An acknowledgement is sent back to the device
