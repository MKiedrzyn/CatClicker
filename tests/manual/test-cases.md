# CatClicker manual test cases

Start each count-based test with the counter at zero. Record the outcome in the Status column after execution.

| ID | Scenario | Steps | Expected result | Status |
| --- | --- | --- | --- | --- |
| TC-01 | Single tap | Launch the app and tap the cat once. | The count increases by one. | |
| TC-02 | Repeated taps | Tap the cat ten times. | The counter shows 10. | |
| TC-03 | Idle state | Tap the cat and wait ten seconds. | The count stays unchanged. | |
| TC-04 | Screen rotation | Tap the cat and rotate the device. | The count survives rotation. See [BUG-01](bug-reports.md). | |
| TC-05 | Layout | Launch the app. | Both the cat image and the counter are visible. | |
| TC-06 | Startup stability | Launch the app. | The app opens without errors or crashes. | |
