# Caption Studio AI — Android starter

This is a native Kotlin + Jetpack Compose Android starter project.

## Current working features
- Native Android app shell
- Four caption-language choices: English, Hindi, Urdu, Hinglish
- Pick a video from the device
- Preview selected video
- Edit a sample caption

## Not connected yet
- Speech-to-text / automatic transcription
- Word-level timestamps
- Caption templates and animation engine
- Burn captions into video and export

These are the next development milestones. The app does not yet generate finished captioned videos.

## Build
The included GitHub Actions workflow builds a debug APK on push to `main` or via Actions > Build Android APK > Run workflow.

Requirements: Android Gradle Plugin 8.7.3, Gradle 8.9+, JDK 17, Android SDK 35.
