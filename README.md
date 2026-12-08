# tauri-camera

An early Pulse prototype (June 2025). I tried building the recorder as a Tauri 2 app before Pulse moved to Expo and React Native.

## What it does

- Onboarding screen that asks for camera and microphone access; on Android the permission check runs in Rust through JNI
- Records video in segments with the browser MediaRecorder, up to 60 seconds in total
- Switches between the front and back camera, and falls back to another camera if the switch fails
- Plays back what was recorded

## Stack

Tauri 2 (Rust), React, TypeScript, Vite. Android project in `src-tauri/gen/android`.

## Run it

```bash
npm install
npm run tauri dev            # desktop
npm run tauri android dev    # Android device or emulator
```
