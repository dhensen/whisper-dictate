# Whisper Dictate

Local speech-to-text dictation using [whisper.cpp](https://github.com/ggerganov/whisper.cpp). Toggle it on, speak, and your words get typed wherever your cursor is.

## Install

| Distribution | Package |
|--------------|---------|
| Arch Linux (or derivative) | [`whisper-dictate-git`](https://aur.archlinux.org/packages/whisper-dictate-git) (AUR) |

```bash
paru -S whisper-dictate-git
```

## Prerequisites

- **Arch Linux** (or derivative)
- [ydotool](https://github.com/ReimuNotMoe/ydotool) for simulating keyboard input
- [libnotify](https://gitlab.gnome.org/GNOME/libnotify) for desktop notifications (`notify-send`)
- [PipeWire](https://pipewire.org/) for recording the microphone (`pw-record`)

### Install whisper.cpp

Install the official `whisper-cpp` package plus **one** `ggml` backend matching your hardware:

| Backend package | GPU | When to use |
|-----------------|-----|-------------|
| `ggml-vulkan` | AMD/NVIDIA/Intel (Vulkan) | Recommended for most GPU-accelerated setups |
| `ggml-cuda` | NVIDIA (CUDA) | If you already have a CUDA stack configured |
| `ggml-hip` | AMD (ROCm) | If you already have a ROCm stack configured |
| *(none)* | None (CPU only) | No compatible GPU, or just want simplicity |

```bash
# Example: Vulkan (most common)
sudo pacman -S whisper-cpp ggml-vulkan ydotool libnotify pipewire-audio
paru -S whisper.cpp-model-large-v3-turbo
```

### Set up ydotool

ydotool needs access to `/dev/uinput`. Create a udev rule:

```bash
sudo tee /etc/udev/rules.d/80-uinput.rules <<'EOF'
KERNEL=="uinput", GROUP="input", MODE="0660", OPTIONS+="static_node=uinput"
EOF
```

Add your user to the `input` group:

```bash
sudo usermod -aG input $USER
```

Reboot for the group and udev changes to take effect, then enable the daemon:

```bash
systemctl --user enable --now ydotool
```

## Usage

Run the script to toggle dictation on/off:

```bash
whisper-dictate-toggle
```

- **First run** starts recording your microphone.
- **Second run** stops recording, transcribes everything you said, and types it at your cursor position.

Desktop notifications will confirm the current state.

### Recording indicator

While recording, a small bar appears at the bottom of the screen with a pulsing red dot, the elapsed time and a live frequency spectrum of your microphone, so you can see that dictation is on and your voice is being picked up. The dot turns grey if no audio arrives, and the bar shows "Transcribing…" after you stop.

The indicator uses the layer-shell protocol (KDE Plasma, Hyprland, Sway, ...) so it never takes keyboard focus away from the window you're dictating into. It needs these optional packages:

```bash
sudo pacman -S python-gobject gtk4 gtk4-layer-shell
```

Without them, or on a desktop without layer-shell support (e.g. GNOME), dictation works the same with only the notifications.

### Bind to a hotkey

For hands-free toggling, bind the script to a keyboard shortcut in your desktop environment.

**Hyprland:**

```
bind = , F9, exec, whisper-dictate-toggle
```

**KDE Plasma:**

1. Open System Settings > Keyboard > Shortcuts
2. Click **+ Add New** > **Command or Script**
3. Set the command to `/usr/bin/whisper-dictate-toggle`
4. Assign your preferred shortcut (e.g. Meta+S)

## Configuration

Settings are read from `~/.config/whisper-dictate/config`, one `NAME=value` per line:

```bash
WHISPER_DICTATE_LANG=nl
WHISPER_DICTATE_OUTPUT=auto
```

An environment variable of the same name overrides the file. The file is the more reliable place, because desktop hotkeys usually don't pass your shell's environment along.

| Variable                    | Default          | Description                                             |
| --------------------------- | ---------------- | ------------------------------------------------------- |
| `WHISPER_DICTATE_MODEL`     | `large-v3-turbo` | Whisper model path                                      |
| `WHISPER_DICTATE_LANG`      | `en`             | Spoken language (e.g. `nl`), or `auto` to detect it     |
| `WHISPER_DICTATE_THREADS`   | `8`              | CPU threads used alongside the GPU                      |
| `WHISPER_DICTATE_KEY_DELAY` | `4`              | ydotool key delay/hold in ms; raise if characters drop  |
| `WHISPER_DICTATE_PORT`      | `8178`           | Local port for the temporary `whisper-server`           |
| `WHISPER_DICTATE_VAD_MODEL` | `~/.local/share/whisper-dictate/ggml-silero-v5.1.2.bin` | Optional Silero VAD model (see below) |
| `WHISPER_DICTATE_OUTPUT`    | `type`           | `type`, `paste` or `auto` (see [Output mode](#output-mode)) |
| `WHISPER_DICTATE_PASTE_MIN_CHARS` | `200`      | With `auto`: paste text of at least this many characters |
| `WHISPER_DICTATE_PASTE_KEY` | `shift+insert`   | Paste shortcut to send: `shift+insert`, `ctrl+v` or `ctrl+shift+v` |
| `WHISPER_DICTATE_HOOK`      | `~/.config/whisper-dictate/hook` | Executable that rewrites the text (see [Hook](#hook)) |
| `WHISPER_DICTATE_HISTORY`   | `1`              | `0` to keep no history                                  |
| `WHISPER_DICTATE_HISTORY_MAX` | `1000`         | Number of history entries to keep; `0` for no limit     |
| `WHISPER_DICTATE_KEEP_AUDIO` | `0`             | `1` to keep every recording (see [Keeping recordings](#keeping-recordings)) |

### Output mode

By default the text is typed key by key with `ydotool`. That works everywhere but takes a while for long dictations. With `WHISPER_DICTATE_OUTPUT=paste` the text is put on the clipboard and pasted instead, which is instant and doesn't depend on your keyboard layout. `auto` types short texts and pastes those of `WHISPER_DICTATE_PASTE_MIN_CHARS` characters or more.

Pasting needs `wl-clipboard` (Wayland); without it the text is typed:

```bash
sudo pacman -S wl-clipboard
```

The default paste shortcut is Shift+Insert, which works in both graphical applications and terminals. Afterwards the previous clipboard content is put back. Only one format of it is restored, plain text if there was any, so formatting of copied rich text is lost.

### Hook

To change the text before it is output, put an executable at `~/.config/whisper-dictate/hook`. It receives the transcript on stdin and what it prints replaces it. Printing nothing outputs nothing. If the hook fails or takes longer than 30 seconds, the original text is used. `WHISPER_DICTATE_LANG` is set in its environment.

```bash
#!/bin/bash
# Write out a few spoken commands.
sed -E 's/ ?\bnew line\b[.,]? ?/\n/gi; s/\bsmiley face\b/:)/gi'
```

```bash
chmod +x ~/.config/whisper-dictate/hook
```

### Voice activity detection (optional, recommended)
### Voice activity detection (optional, recommended)

With a Silero VAD model in place, silence is skipped before transcription, which stops Whisper from hallucinating text during pauses:

```bash
mkdir -p ~/.local/share/whisper-dictate
curl -L -o ~/.local/share/whisper-dictate/ggml-silero-v5.1.2.bin \
  https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v5.1.2.bin
```

## History and recovery

Everything below is stored in `~/.local/share/whisper-dictate/`, readable only by you.

### Last transcript

The most recent transcript is saved to `last.txt` before it is typed, so nothing is lost when the text lands in the wrong window or typing fails. To output it again at the cursor:

```bash
whisper-dictate-toggle --last
```

This is worth binding to a second hotkey.

### History

Every dictation is appended to `history.jsonl`, one JSON object per line with the time, the text, the length of the recording and, if a hook changed the text, the original as `raw`. Set `WHISPER_DICTATE_HISTORY=0` to turn it off.

### Tray icon and history window

`whisper-dictate-tray` puts a microphone icon in the system tray, which turns into a record icon while dictation is on. Clicking it opens the history, where you can search, copy, replay and delete past dictations and switch keeping recordings on or off. The context menu can start and stop dictation and copy the last transcript.

It needs `python-gobject` and `gtk4`, and a tray that supports StatusNotifierItem (KDE Plasma, waybar, ...).

The tray only runs when you start it; nothing launches it automatically. Run `whisper-dictate-tray` or pick "Whisper Dictate" from the application launcher. It opens the history window and stays in the tray until you choose Quit from its menu; closing the window only hides it.

To start it hidden in the tray with every session, add an autostart entry:

```bash
mkdir -p ~/.config/autostart
sed 's/^Exec=.*/Exec=whisper-dictate-tray --hidden/' \
    /usr/share/applications/whisper-dictate-tray.desktop \
    > ~/.config/autostart/whisper-dictate-tray.desktop
```

The tray is optional. Without it, dictation and the history file work the same, and running `whisper-dictate-tray` opens the history window on its own.

### Keeping recordings

Recordings are deleted after transcription. To keep them, for example to build a dataset for fine-tuning a model on your voice, set `WHISPER_DICTATE_KEEP_AUDIO=1` or use the switch in the history window. Each recording is then saved as `audio/<date>-<time>.wav` (16 kHz mono) with its transcript next to it as a `.txt` file, and the history entry points to it.

Deleting a history entry in the window deletes its recording too. Recordings are never removed automatically, so they stay when old entries drop out of the history.

## How it works

1. `pw-record` captures microphone audio (16 kHz mono) to a temporary WAV file, while `whisper-server` loads the model onto the GPU in the background
2. On the second toggle, the recorder is stopped and the whole recording is sent to the local server for transcription in one pass, after which the server exits
3. Non-speech annotations such as `[BLANK_AUDIO]` or `(music)` are stripped
4. The text is passed through the hook, if there is one, and saved
5. `ydotool type` simulates keyboard input to type the transcription at your cursor, or the text is pasted from the clipboard

The recorder and server run as transient systemd user units (`whisper-dictate-rec`, `whisper-dictate-server`) so they survive the hotkey launcher. Logs from the server are in `$XDG_RUNTIME_DIR/whisper-dictate/server.log`.

## Issues

Issues related to third-party dependencies (whisper.cpp, ydotool, etc.) should be reported at their respective upstream repositories, not here. This project is only the toggling/typing wrapper around them.

## Contributing

Contributions are welcome! Please open a PR that clearly states what problem is being solved.
