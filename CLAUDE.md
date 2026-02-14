# OpenWhisper — Agent Guide

## What This Is

macOS menu bar voice-to-text app using local whisper.cpp. Non-sandboxed, SwiftUI, targets macOS 14+. Bundle ID: `com.openwhisper.OpenWhisper`, current version 0.2.0.

## Build

```bash
brew install xcodegen
xcodegen generate
xcodebuild -scheme OpenWhisper -configuration Debug -derivedDataPath .build build \
  CODE_SIGN_IDENTITY="Apple Development" CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM=T2ZTUY8F2X
```

The Xcode project (`*.xcodeproj`) is gitignored — always regenerate with `xcodegen generate` before building.

**Always pass `CODE_SIGN_IDENTITY="Apple Development" CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM=T2ZTUY8F2X`** when building debug builds. These override the ad-hoc signing in `project.yml` so that macOS preserves Microphone and Accessibility permissions across rebuilds. Without them, every rebuild invalidates granted permissions.

## Dependencies (SPM)

Managed in `project.yml` under `packages:`:

- **SwiftWhisper** (`branch: fast`) — whisper.cpp Swift bindings for local transcription
- **KeyboardShortcuts** (`from: 2.4.0`) — Global hotkey registration and management
- **Sparkle** (`from: 2.8.1`) — Auto-update framework with EdDSA signing

## Architecture

`AppState` is the central `@Observable` orchestrator. Everything flows through it:

```
Hotkey → AudioRecorder (AVAudioEngine, 16kHz mono Float32)
       → TranscriptionService (SwiftWhisper)
       → PasteService (clipboard + CGEvent Cmd+V)
       → HistoryStore (UserDefaults persistence)
```

### Source Files

All source lives under `OpenWhisper/`:

**App lifecycle:**
- `OpenWhisperApp.swift` — `@main` entry point, owns `AppState` + Sparkle updater, sets up MenuBarExtra
- `AppState.swift` — Central state: recording, transcription, overlay lifecycle, hotkey registration
- `AppDelegate.swift` — Window visibility management and dock icon toggling
- `Permissions.swift` — Microphone + Accessibility permission check/request utilities

**Audio & Transcription:**
- `Audio/AudioRecorder.swift` — AVAudioEngine recorder (16kHz mono Float32), RMS level metering at 30fps
- `Transcription/TranscriptionService.swift` — SwiftWhisper wrapper, filters artifacts (`<|...|>`, `[TAGS]`, `(TAGS)`, musical notes)
- `Transcription/ModelManager.swift` — Downloads ggml-base.en model (~148MB) from HuggingFace on first launch; checks bundle first (release builds), falls back to `~/Library/Application Support/OpenWhisper/Models/`

**Input & Output:**
- `Hotkey/HotkeyNames.swift` — Default hotkey definitions (Cmd+' for toggle, Escape for cancel)
- `Paste/PasteService.swift` — Saves clipboard → sets text → simulates CGEvent Cmd+V → restores clipboard after 150ms
- `HistoryStore.swift` — UserDefaults-backed transcription history (`TranscriptionEntry` model)

**Overlay:**
- `Overlay/OverlayState.swift` — Phase enum: hidden, recording, transcribing, cancelled, accessibilityRequired
- `Overlay/OverlayController.swift` — NSPanel management for the floating overlay
- `Overlay/RecordingOverlayPanel.swift` — NSPanel subclass (floating, non-activating, bottom-center of active screen)

**Views:**
- `Views/MenuBarMenuView.swift` — Menu bar dropdown; dynamically reads hotkey from KeyboardShortcuts
- `Views/MainWindowView.swift` — Tabbed interface: Home, Settings, History (`AppTab` enum)
- `Views/SettingsTabView.swift` — Settings tab in main window (launch at login, model status, hotkey config)
- `Views/SettingsView.swift` — Legacy settings panel (superseded by SettingsTabView)
- `Views/HistoryView.swift` — Transcription history with copy/delete actions
- `Views/RecordingOverlayContent.swift` — SwiftUI overlay content for each phase, `PulsingModifier`
- `Views/WaveformView.swift` — 24-bar animated waveform visualization
- `Views/ShortcutRecorder.swift` — Custom recorder that captures Escape and other keys the built-in KeyboardShortcuts.Recorder intercepts

## Key Nuances

### Project Generation
- `project.yml` is the source of truth — never edit the `.xcodeproj` directly
- Info.plist keys (SUFeedURL, SUPublicEDKey, etc.) are managed in `project.yml` under `info.properties`, not in `Info.plist` directly (xcodegen merges them)

### Code Signing
- `project.yml` uses `CODE_SIGN_IDENTITY: "-"` (ad-hoc) so anyone can clone and build
- CI overrides with `Developer ID Application` at build time via xcodebuild args
- No `DEVELOPMENT_TEAM` or `CODE_SIGN_STYLE` in project.yml — CI provides these
- To build locally with a dev cert (persists Accessibility/Microphone permissions across rebuilds):
  ```bash
  xcodebuild ... CODE_SIGN_IDENTITY="Apple Development" CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM=T2ZTUY8F2X
  ```
- Ad-hoc signed builds lose granted permissions every rebuild — use a real cert during development

### Non-Sandboxed
- Required for `CGEvent` paste simulation (Accessibility API)
- Entitlements only has `com.apple.security.device.audio-input`
- User must manually grant Accessibility permission in System Settings

### Sparkle Auto-Updates
- `SPUStandardUpdaterController` is created in `OpenWhisperApp.swift`
- `SUPublicEDKey` in project.yml contains the hardcoded EdDSA public key
- Menu bar has "Check for Updates..." item
- `appcast.xml` in repo root is the generated update feed

### ShortcutRecorder (Custom)
- We use a custom `ShortcutRecorder` instead of `KeyboardShortcuts.Recorder` because the built-in one intercepts Escape (used as cancel hotkey)
- Uses `NSEvent.addLocalMonitorForEvents` to capture raw key events
- Key display uses `UCKeyTranslate` for proper character mapping

### Menu Bar Hotkey Sync
- The recording button in `MenuBarMenuView` dynamically reads the configured shortcut via `KeyboardShortcuts.getShortcut(for:)` and converts it to SwiftUI's `.keyboardShortcut()` modifier
- Conversion helpers are in a `@MainActor` extension on `KeyboardShortcuts.Shortcut` (same file)

### Overlay System
- `RecordingOverlayPanel` is an `NSPanel` (floating, non-activating) positioned at bottom-center of the active screen
- Phases: recording (waveform + red dot), transcribing (spinner), cancelled (X + text, auto-dismiss 0.8s), accessibilityRequired (red X + prompt, auto-dismiss 3s)

### Launch at Login
- Uses `SMAppService.mainApp` (ServiceManagement framework, macOS 13+)
- Toggle in Settings reverts on failure

### Model Management
- Release builds bundle the model in `OpenWhisper/Resources/Models/`
- `ModelManager` checks `Bundle.main` first, then falls back to downloading to `~/Library/Application Support/OpenWhisper/Models/ggml-base.en.bin`
- `bin/download_model` script handles downloading; respects `SKIP_MODEL_DOWNLOAD=1` env var (used in CI)

## CI

- `.github/workflows/build.yml` — CI build on push/PR to main
- Runs on macOS 15
- Sets `SKIP_MODEL_DOWNLOAD=1` so the ~148MB model isn't downloaded during CI
- Uses ad-hoc signing (no certificates needed)

## Scripts

- `bin/create_release <version>` — Full release pipeline: xcodegen → archive → code sign → notarize → DMG → Sparkle sign → appcast.xml → GitHub Release
- `bin/download_model` — Downloads ggml-base.en.bin from HuggingFace; skips if already present or `SKIP_MODEL_DOWNLOAD=1`

## Releasing

Releases are created locally via `bin/create_release`:

```bash
bin/create_release 0.2.0
```

The script handles: xcodegen → archive → code sign (Developer ID) → notarize → DMG → Sparkle sign → appcast.xml → GitHub Release. It also stores `.app` bundles in `~/.openwhisper-releases/` for delta update generation.

Prerequisites:
- `Developer ID Application` certificate in keychain
- Sparkle EdDSA key (`generate_keys` from Sparkle SPM artifact)
- Notarization credentials stored via `xcrun notarytool store-credentials notarytool`
- CLI tools: `xcodegen`, `create-dmg`, `gh`

## Testing

No unit tests or integration tests exist in the repository currently.
