# Gorilla Gore VR Android project

This repository packages the uploaded Gorilla Gore VR HTML game in a basic Android WebView app.

## Build the APK

1. Open the **Actions** tab in this repository.
2. Select **Build Gorilla Gore VR APK**.
3. Press **Run workflow** (or wait for the automatic build after a push).
4. Open the completed run and download the **Gorilla-Gore-VR-APK** artifact.
5. Extract the ZIP to get `app-debug.apk`, then install it on your Android device.

## Important compatibility note

This APK embeds the original game in Android WebView. It supports WebGL rendering and gamepad input where available, but Android WebView does not provide the full WebXR immersive-VR browser feature. The in-game **Enter VR** button may report that VR is unsupported. For headset VR, use a WebXR-capable headset browser; this wrapper alone does not turn WebView into a WebXR runtime. The game also loads Three.js from a CDN, so internet access is required.
