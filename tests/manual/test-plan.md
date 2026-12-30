# CatClicker test plan

**Android · v1.0 · 24 July 2025 · Michał Kiedrzyn**

## Objective and scope

Verify that each tap increments the counter once. Check the layout, repeated taps, orientation changes and responsiveness across screen sizes. The app works offline. API and security testing are outside the scope of this plan.

## Approach

Run manual and exploratory tests on a physical Android device or emulator using Android Studio. Use the [checklist](checklist.md) directly or track results in Google Sheets or TestRail. Repeat regression tests for subsequent releases. Automated UI coverage is planned.

## Entry and exit criteria

- Start when a build is available and installed on the test device.
- Finish when all [test cases](test-cases.md) have passed or the outstanding defects have been accepted.

## Schedule and risks

Allow one day for planning and one day for manual execution. Report defects as they occur. The single interaction limits coverage of complex user journeys. Unannounced layout changes may require updates to the test cases.
