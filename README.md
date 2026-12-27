# Grid-Experiment

Android demo of Jetpack Compose `LazyVerticalGrid` that displays user-entered text in 12 different styles.

## Features

- Enter text and preview it across 12 grid card styles (`TextBoxStyle`).
- Local persistence for saved images using Room (`SavedImageDao` / `ImageDatabase`).
- Compose UI instrumented test (`GridScreenTest`) and a GitHub Actions pipeline (`.github/workflows/grid-app-pipeline.yml`).

## Tech stack

- Kotlin, Jetpack Compose, Material 3
- Hilt, Room (KSP), Navigation Compose, Kotlin Coroutines, Coil 3
- JUnit 4, Espresso, Compose UI Test

## Setup

- Android 7.0 (`minSdk 24`) or newer; `compileSdk` / `targetSdk` 35.
- Open the repository in Android Studio and run the `app` module.
