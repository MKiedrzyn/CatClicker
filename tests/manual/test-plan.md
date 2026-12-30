# CatClicker test plan

**Android · v1.0 · 24 July 2025 · Michał Kiedrzyn**

## Objective and scope

Check that each tap adds one to the count. Check the layout, repeated taps, orientation changes and responsiveness across screen sizes. The app works offline. API and security testing are outside the scope of this plan.

## Approach

Run manual and exploratory tests on a physical Android device or emulator using Android Studio. Use the [checklist](checklist.md) directly or track results in Google Sheets or TestRail. Run the regression tests again for each release. I plan to automate the UI tests.

## Entry and exit criteria

- Start when a build is available and installed on the test device.
- Finish when all [test cases](test-cases.md) have passed or the outstanding defects have been accepted.

## Schedule and risks

Plan one day to prepare the tests and one day to run them. Report bugs as you find them. If the layout changes, check whether the steps still match the app.
