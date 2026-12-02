<img src="assets/icon.svg" width="64" height="64" alt="">

# LedVisual

Native desktop tray/menu bar utility for **macOS** and **Windows** that captures on-screen context, queries a Google AI Studio model (**Gemini Decision 1** by default via the zero-output-token Decisions API, with Gemini 3.5 Flash Lite, Gemini 3.5 Flash, and Gemma 4 selectable in Settings), and signals numeric status codes via your keyboard's **Caps Lock LED** for non-intrusive hardware feedback.

## Behavior

- **Tap hotkey** (default `⌥Space` on macOS, editable to any key, modifier combo, or standalone modifier): captures a screenshot of the display under your cursor and sends it to the selected AI model.
- **Press & hold hotkey** (`≥ 350ms`): records deduplicated keyframes while you scroll through long documents, then sends them on release.
- **Hardware LED status signaling**:
  - **Single code** (e.g. `3`): blinks the Caps Lock LED **3 short times**, then stops.
  - **Multi-part code** (e.g. `1, 3`): blinks **1 time**, pauses clearly, then blinks **3 times**.
  - **Failed request / no actionable input**: **1 long blink** (`~1.4s`).
  - Restores your original Caps Lock state cleanly after blinking.

## Build & Run

### macOS

```bash
# Run unit tests
swift test

# Build release .app bundle (dist/LedVisual.app)
./scripts/build-app.sh
open dist/LedVisual.app

# Build compressed macOS installer DMG (dist/LedVisual-macOS-arm64.dmg)
./scripts/build-dmg.sh
