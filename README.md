# Kingshot Recorder

Records Kingshot from your Android emulator at higher quality than OBS, and has a built-in **Blurrer** that hides the in-game chat in your videos before you share them.

It can also record a whole screen or a single window, and can record an emulator and your screen at the same time. Windows only.

| | Version | Status |
|---|---|---|
| **Windows** | 2.1.16 | Current release, with automatic updates. |

## Install

1. Download **KingshotRecorder-win-Setup.exe** from the [latest release](https://github.com/wlfkkkk/Kingshot-Recorder/releases/latest) and run it.
2. It installs for your user only, with no admin rights, and adds a Start menu and Desktop shortcut. The installed program is about 110 MB.
3. Windows may show "Windows protected your PC" because the installer is not signed. Click **More info** and then **Run anyway**.

**You need:** Windows 10 or 11 (64-bit), and LDPlayer 9, BlueStacks 5 or MuMuPlayer 12 with ADB turned on in the emulator's settings. MuMuPlayer support is new in 2.1.16 and has not been tested on a real MuMuPlayer yet, so make a short test recording first. A graphics card is optional (see below).

## Updates

The app updates itself from this page's releases. Click the gear button and choose **Check for updates**. Only the changed files are downloaded (usually a few hundred KB to about 10 MB), and your settings and videos stay as they are. The app never updates during a recording or a blur.

## Access key

On the first start the app asks for a key, which you get from the person who shared the app with you. It is asked once on each computer (tick **Show the key** to check what you pasted; it is asked again if a later version changes the key). This is a simple gate to keep casual users out, not real protection.

## Record

1. Start your emulator and open Kingshot.
2. In Kingshot Recorder, pick the emulator, a screen or a window to record. You can record two sources at once (for example an emulator and the whole screen). With two emulator instances, you can switch which instance is the second source during a dual recording, and the sound follows the instance.
3. Choose a **quality**: Low, Medium or High (about 3.6 to 5.4 GB per hour for an emulator in AV1; more in HEVC or H.264). Medium is the usual choice.
4. Press **Start recording**, play, and press **Stop & save** when you are done.

The video is encoded while you record, so saving at the end is quick. If the screen capture is lost (a lock screen, a security prompt), the app restarts it by itself and tells you which part has no picture. After saving, a small window asks **"What gamemode were you in?"** and names the video for you, for example `Swordland_31.10.2026` (you can skip it or switch it off). It remembers the last gamemode you picked. The **Saved** box can show the video in its folder, play it or copy its path. Recordings older than 24 hours move into an **Old Videos** folder by themselves (also switchable).

Recordings are saved to `Videos\KSR Original`, and blurred videos to `Videos\KSR Blurred`. You can change the folders in the gear panel. The PC stays awake while you record or blur (the screen may still turn off).

## Blur

Open the **Blur** tab, tick the recordings you want to blur and start. The Blurrer:

- finds the chat in the video (the chat screen, the bar at the bottom, and the Tri-Alliance Clash chat) and blurs only the parts that show it, only while it is visible; pop-up cards stay sharp while the chat beside them is blurred;
- switches the blur on and off on the exact frame, so nothing leaks and nothing is blurred longer than needed;
- checks its own result in every frame of the finished video, and re-blurs a spot by itself if it finds one;
- shows each step with its own bar and time left, and a **Notes** button next to each blurred video opens a short report: a clear verdict first (safe to upload or not, with the times to look at), then what was done;
- keeps finished parts if it is stopped, and continues from there unless you tick Start over;
- works on emulator recordings and on phone recordings (including iPhone and long recordings with a changing frame rate).

Blurred videos go to the **KSR Blurred** folder. The check reports are kept in the Logs folder (in a `reports` subfolder), so the folder you upload from holds only videos. You can drag files onto the Blur tab. The sound is left out of the blurred video unless you switch on **Keep sound**. Nothing is ticked for you: you choose which videos to blur.

Right-click a video for more: play the blurred video or show it in its folder, open the check notes, trim the start and end (as a copy), copy a title and description, or open the YouTube chapter list. The Blurrer can also put the PC to sleep when it is finished.

**Quality presets for the blurred video:** Tiny, Compact, Small, Balanced, High, Very high, Ultra and Maximum. The list shows the approximate size per hour of each (1.3 GB/h up to 4.3 GB/h). High (3 GB/h) is the recommended one.

## Graphics cards

The encoder is chosen automatically: **NVIDIA** (NVENC) first, then **AMD** (AMF), then **Intel** (QSV), and finally the **CPU**, which works on any PC but is much slower. On NVIDIA cards the scan and the emulator recordings also use the GPU for decoding. In long videos the search for the chat runs in 2 or 3 pieces at once, if the PC has room for it. While other programs keep your PC busy, the Blurrer uses fewer parts at once so the PC stays smooth.

## Disk space

**Disk use and kept files** in the gear panel shows how much room your recordings, blurs and leftovers take. You can delete leftovers there; nothing is deleted unless you tick it and confirm.

## Problems?

Every recording and blur writes a log. When you report a bug, click **Collect diagnostics** in the gear panel. It makes one zip in the Logs folder with the ends of the logs and your computer's specs. Names, addresses, serials and keys are replaced as far as the app can tell, and nothing is sent anywhere. Look through the zip before you share it. The full log files are behind the **Logs folder** button; they also contain folder paths.

---

Kingshot Recorder by wlfk - 685

Copyright (c) 2026 wlfk - 685. All rights reserved. Not open source: you may not copy, modify or redistribute this program or its code, with or without AI tools. See LICENSE.txt. The third-party programs it uses (FFmpeg, scrcpy, NumPy and others) keep their own licenses: see THIRD-PARTY-NOTICES.txt. The source of the FFmpeg 9.1 build is attached to the release.
