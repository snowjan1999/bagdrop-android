# Bag-drop identity check (Android, Kotlin)

A small Android project (Kotlin) for this. Matches the traveller at a self-service bag drop.

The kiosk captures a face, matches it to the boarding record, and calls staff on a miss.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Lift whatever's useful here into your own project.
