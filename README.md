# SpeakInCharacter

**Speak naturally. Stay in character.**

SpeakInCharacter is a Windows voice companion for roleplay and everyday chat. Speak in any language (including Russian/English mixtures); OpenAI transcribes your voice and rewrites the **same message** in your chosen language and character style. Review the result, then paste it manually wherever you want.

**Version 1.0.0** · Windows x64 · portable application

## Download and run

**[Download SpeakInCharacter 1.0.0 for Windows](https://github.com/nick-sidorin/speak-in-character/releases/download/v1.0.0/SpeakInCharacter-v1.0.0-Windows-x64-portable.zip)** · [Release notes and SHA-256 checksum](https://github.com/nick-sidorin/speak-in-character/releases/tag/v1.0.0)

1. Extract the **whole ZIP** into a new folder and launch `SpeakInCharacter.exe`. Visual Studio and Node.js are **not** needed.
2. Configure your personal OpenAI API key in **Settings**. API usage is billed separately from ChatGPT.
3. Hold **Caps Lock**, speak, then release. Review the rewritten/translated line and manually paste it with **Ctrl + V** into your chat.
4. The editor appears in the taskbar and Alt-Tab; the small HUD stays above other windows. Use **borderless/windowed fullscreen** for games.
5. Closing the editor hides it to the tray. Click the tray icon or press **Ctrl + Shift + O** to reopen it. Tray **Quit** or the editor's **Exit** button fully closes the app.

**Updating:** fully quit the old instance through the tray before launching a new version. Extract releases into separate versioned folders; this also avoids stale Explorer icon caching. Settings, encrypted API keys, presets, shortcuts, positions and history remain in the original `%APPDATA%\InCharacter` directory.

The portable build is unsigned. Windows SmartScreen or Chrome may display download/run warnings; a browser verdict alone does not establish its cause.

## Demo

### Main window
<img width="30%" alt="Screenshot 2026-11-08 163012" src="https://github.com/user-attachments/assets/a4a52292-ff3d-4ed3-892f-e9b38727c3d7" />
<img width="30%" alt="Screenshot 2026-11-08 163042" src="https://github.com/user-attachments/assets/cf4b4514-35d9-4608-9c4d-b602f61eb8ff" />
<img width="30%" alt="Screenshot 2026-11-08 163059" src="https://github.com/user-attachments/assets/99fa8ef7-9687-4da2-b107-9a642dfdc3d2" />

### Overlay states
<img width="262" height="201" alt="Screenshot 2026-11-08 163426" src="https://github.com/user-attachments/assets/9306814f-05bb-415b-a326-58ed21419447" />
<img width="218" height="135" alt="Screenshot 2026-11-08 163504" src="https://github.com/user-attachments/assets/98ab9e35-4487-4207-b57c-37a0fac5dab1" />

## First stable release

Version 1.0.0 brings together the owner-tested compact editor, independent transparent HUD, persistent tray behavior, local recording archive, five interface languages, configurable hotkeys and the approved elven microphone icon. Recordings and draft text stay under your control: the app never sends messages to games automatically.

Development previews remain available from the named artifact on their specific [CI run](https://github.com/nick-sidorin/speak-in-character/actions/workflows/ci.yml).

## How it works

1. **Record:** hold the push-to-talk shortcut, speak naturally in one or more languages, then release it. Very short taps and near-silent longer recordings are discarded locally.
2. **Transcribe:** using your OpenAI API key, `gpt-4o-transcribe` converts the recording into text in its original language(s), without translating or styling it.
3. **Rewrite:** `gpt-4.1-mini` turns the transcript into a natural message in your chosen reply language, using the optional speech preset and additional context. Your meaning comes first; additional context takes precedence over conflicting preset instructions.
4. **Review and paste:** the result appears in the editor and is automatically copied to your clipboard. You can edit the text or retry the rewrite before manually pasting and sending it in your game or chat.

The overlay shows recording and processing status without taking focus away from the game. Accepted recordings and their results are saved locally in History. Without an API key, recording and playback still work locally.

## Persistent history and speaking statistics (v0.10.0)

Open **History** to view recordings from **all sessions**, grouped by date, with audio playback, transcript/reply restore, and exports. You can review:

- Total **recordings** accepted, **speaking minutes**, and **recognized words** across all sessions.
- **Estimated combined API costs** (transcription + rewriting). These are estimates, not the actual amount invoiced by OpenAI.
- The number of retained recordings and their **managed audio storage size**.

**Storage:** metadata and lifetime counters live in `%APPDATA%\\InCharacter\\recording-history.json`; audio files are stored in `%APPDATA%\\InCharacter\\recordings\\`. Keeping the original user-data directory name protects saved settings and encrypted API keys across the rename. Data is never uploaded to SpeakInCharacter servers; approved recordings still go directly to OpenAI if API processing is enabled.

**Clean up:** delete a single recording, delete recordings older than 7/30/90 days, or **delete all history, audio and lifetime statistics**. Every destructive action requires confirmation. Removing individual/older audio **does not reset lifetime counters**; clearing absolutely everything resets them. Deletion only touches managed audio inside the app's own folder and metadata. Separately exported audio files are **never** automatically removed.

**Upgrades:** prior versions stored recordings only in volatile memory, so entries from sessions that ended before v0.10.0 cannot be recovered automatically. The new archive starts recording on first use of v0.10.0.

## Hotkeys and Windows behavior

| Action | Default |
| --- | --- |
| Hold to record | **Caps Lock** |
| Show/hide panel | **Ctrl + Shift + O** |
| Move HUD | **Ctrl + Shift + M** |

Change them in **Settings → Keyboard shortcuts**: select **Assign**, press a single key or combination, and it's saved immediately. **Esc** cancels assignment. Single keys like Caps Lock and F1–F12 can be used, as can modifier combinations (Ctrl, Shift, Alt plus a primary key). The same primary key cannot be assigned to two different actions.

The Windows helper in `native/hotkey.cs` uses a limited `WH_KEYBOARD_LL` hook to **suppress only assigned shortcuts**: Caps Lock should not toggle typing case; Ctrl + Shift + O should not also activate the browser's shortcut. This behavior needs testing with your particular game and keyboard setup. Other software using the same shortcut (for example Whisper Flow on Caps Lock), elevated applications, secure desktop or games using raw input can conflict. Do not rely on one app always taking precedence.

The helper reports only shortcut actions to Electron; it does not log keystrokes, synthesize game input or read game memory. Interception pauses while assigning a new binding.

## Manage speech presets

The neutral core prompt has **no hardcoded World of Warcraft or dwarf assumptions**. Each style is a JSON file bundled in [`presets/`](presets). To add your own without rebuilding:

1. Open **Settings → Speech presets → Open folder**.
2. Add a UTF-8 `.json` file to the personal presets folder.
3. Press **Reload presets** and select the preset on **Reply**.

A personal preset with the same `id` overrides the bundled one. See [the schema and example](presets/README.md). Presets are kept locally until selected; when processing, the chosen preset's instructions and recognition hints are sent to OpenAI.

## Privacy and costs

- **Without an API key:** microphone recording and playback remain local.
- **With an API key:** completed, accepted recordings go to OpenAI for transcription; the transcript, additional context and selected style instructions go to OpenAI for rewriting.
- **Clipboard:** the result is copied locally; SpeakInCharacter **does not** send messages into games or chats automatically.
- **API billing:** independent from ChatGPT. The app shows an estimate using the approximate `gpt-4o-transcribe` rate of **$0.006 per minute** plus text token usage for `gpt-4.1-mini`. Check actual charges in [OpenAI Usage](https://platform.openai.com/usage).
- **Key storage:** Electron `safeStorage`/Windows DPAPI. No API key in the repository. No built-in telemetry or analytics.

## Windows implementation

- Electron + React + TypeScript.
- `electron/main.ts` — windows, positioning, keyboard-helper lifecycle and IPC.
- `electron/ai.ts` — transcription, rewrite prompt and API key handling.
- `electron/presets.ts` — file-based speech presets.
- `native/hotkey.cs` — Windows keyboard shortcut interception, including a routing self-test.
- `src/App.tsx` and `src/styles.css` — recorder, conservative signal-level silence check, history and UI.
- `.github/workflows/windows.yml` — Windows CI build with native helper tests.

To develop from source, install Node.js 22+ and run:

```bash
npm ci
npm run typecheck
npm run build
npm run dev
```

To package on Windows: compile `native/hotkey.cs` into `native/hotkey.exe` using the .NET Framework C# compiler, then run `npm run dist:win`. The GitHub Actions Windows workflow performs those steps for you.

**CI policy:** pull requests run TypeScript/build checks, native Windows hotkey tests, UI-language validation and full Windows x64 packaging. The required aggregate check is **`CI / required`**; both jobs must succeed. Regular pushes to `main` do **not** trigger builds or public releases. Manual preview workflows remain available. A stable `vX.Y.Z` tag on a commit in `main`, matching `package.json`, triggers the release workflow. It reruns the same CI against that tag and publishes the portable ZIP and `SHA256SUMS.txt` only after all checks pass. Release notes live in `.github/release-notes/`; reruns can select the existing tag through `workflow_dispatch`. Dependencies are pinned by `package-lock.json`.

Licensed under MIT.

**Windows alpha-corner caveat:** Electron/Windows DWM may display an inactive rectangular frame behind transparent rounded corners on some Windows 11 builds. v0.10.2 disables native rounded corners while retaining CSS-rendered rounded content; this is an experimental mitigation, not a confirmed fix on every GPU/Windows configuration.
