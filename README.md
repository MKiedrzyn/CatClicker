# CatClicker for Android

I built this small Android app in Kotlin with Jetpack Compose to practice manual testing. Each tap on the cat adds one to the counter. What happens if you rotate the phone after three taps?

![CatClicker-demo](https://github.com/user-attachments/assets/d434ecba-be85-4fde-b178-9ff9e64d15af)

## Run the app

1. Clone this repository with `git clone https://github.com/MKiedrzyn/CatClicker.git`.
2. Open the project in Android Studio and let Gradle sync.
3. Select an emulator or connected Android device and run the app.
4. Tap the cat three times, rotate the screen and compare the result with [BUG-01](tests/manual/bug-reports.md).

## Manual QA documentation

The [test plan](tests/manual/test-plan.md) explains what I checked. For a quick run, use the [checklist](tests/manual/checklist.md). The [six test cases](tests/manual/test-cases.md) include steps and expected results.
