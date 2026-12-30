# BUG-01 · Counter resets after screen rotation

**Priority** High  
**Environment** Android 14, Asus Zenfone 10 emulator  
**Related test** [TC-04](test-cases.md)

## Steps to reproduce

1. Launch CatClicker in portrait mode.
2. Tap the cat three times and confirm the counter shows 3.
3. Rotate the device to landscape mode.
4. Check the counter.

**Expected result** — The counter still shows 3.

**Actual result** — The counter resets to 0.

## Evidence recorded

- [x] Screenshot
- [ ] Logcat
