# AI Video Studio

Electron + React desktop app: DeepSeek plans edits, Gemini reads images, Runway generates scenes, FFmpeg exports MP4.

**Status:** no installer has been built and the app has never been launched. Only the store/undo logic and FFmpeg export are tested.

## Get installers (no tools needed on your computer)
1. Upload this folder to a GitHub repository (include the hidden `.github` folder).
2. Open Actions → installers → Run workflow.
3. Download the artifacts: DMG and ZIP (`macos-latest` = Apple Silicon, `macos-15-intel` = Intel) or EXE (Windows).

## Build locally (Node 22.13+)
`npm install && npm test && npm run dist` writes to `release/`, for your machine’s OS and CPU. `npm run dev` runs without packaging.

## First launch
The apps are not notarized. On macOS, if it is blocked or “damaged”, run `xattr -cr "/Applications/AI Video Studio.app"`. On Windows, choose More info → Run anyway.

## Use
1. Settings: add DeepSeek and Runway keys, plus Gemini if you use images.
2. New project → Add images → describe the video → Send.
3. Generate, preview, ask for changes, generate only the changed scenes, Export MP4.

Keys are encrypted with Electron safeStorage and never returned to the UI. Projects, media and `app.log` live in the app’s user-data folder.

## Limitations
- Video is 16:9 only. Scenes are 2–10 s. Clip audio is dropped; you can add one music track.
- Undo is the only version control (no version picker, no redo). Undoing during generation abandons that task.
- No project rename or delete. No custom app icon.
- Provider calls are untested against the live APIs. Dependencies have no lockfile and are not type-checked (`npm run typecheck`).
