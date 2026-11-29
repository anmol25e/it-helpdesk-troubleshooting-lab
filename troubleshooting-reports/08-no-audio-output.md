# Troubleshooting Report #08 — No Audio Output

**Status:** Resolved  
**Issue:** No sound output and a red `X` appears on the taskbar volume icon.

## 1. Reported Problem

A user reported having no audio during meetings and seeing a red `X` over the speaker icon.

## 2. Initial Investigation

- Checked the taskbar audio indicator (confirmed no output device installed).
- Opened **Device Manager** (`Win + X`) and expanded **Sound, video and game controllers**.

## 3. Findings

The system's audio adapter was disabled in Device Manager (indicated by the downward arrow icon).

![Audio Disabled Before](../screenshots/08-audio-before.png)

## 4. Resolution

Right-clicked the audio device in **Device Manager** and selected **Enable device**. Verified in **Properties → General** that device status read _"This device is working properly."_

## 5. Verification

Confirmed the downward arrow cleared in Device Manager, the red `X` disappeared from the taskbar speaker icon, and the volume slider became active.

![Audio Enabled After](../screenshots/08-audio-after.png)

## 6. Tools Used

Device Manager.

## 7. What I Learned

Device Manager icons (downward arrow for disabled, yellow exclamation mark for driver error) quickly distinguish a disabled device from a missing or corrupt driver.
