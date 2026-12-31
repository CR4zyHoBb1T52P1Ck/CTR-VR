# CTR VR for Steam Frame | Early Release – Pre-1.0 Standalone Build Beta Test

This beta is for people who want to run CTR VR locally on a Steam Frame with PC streaming disconnected. Thanks to everyone who helped test the earlier preview. Standalone development has resumed, and I’d love to hear how this plays on your headset.

**This is an early community test. Native 72 Hz remains a goal.** If choppy VR makes you uncomfortable, please skip this build or stop as soon as you feel discomfort. The [stable Windows and PC VR release](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/tag/v0.3.1) remains available.

## Choose one player download

- [Build 46 — current beta](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/ctr-vr-v0.3.2-frame-beta.1-build-46.zip) specializes repeated vertex projection work. It passed desktop checks. Its performance and comfort on Frame still need player testing.
- [Build 42 — headset-tested fallback](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/ctr-vr-v0.3.2-frame-beta.1-build-42.zip) is the strongest reference in our recent one-lap tests. Start here if you want the best measured option. It uses the older, smaller log size limit.

Each ZIP contains an update for an existing compatible installation, the matching settings profile, controller bindings, a read-only checker and instructions. **You supply the game data and a working Steam Frame Proton setup.** Neither archive contains a disc image, Steam, Proton or a Windows installer. No automatic headset connection or deployment is included.

## Getting started

1. Read [the installation and rollback guide](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/INSTALL-FRAME.md). Close CTR and back up the files you will replace, including your launch options.
2. Extract one ZIP into a separate folder. Copy the contents of its overlay directory into the prepared game folder. Keep CTR-VR.exe and CTR-Frame-Trial.txt together. Do not edit the text file.
3. Use the included Python helper on Frame to check the installation and print the Steam launch options. Keep your existing VR title configuration and working Proton version.
4. Set the headset to 72 Hz before Play. Use local Steam Home with PC streaming off. Try a short session first.

## What has changed since the November preview

- The renderer avoids repeated work on empty draw calls, reuses projected vertices within a model, groups compatible geometry and conservatively rejects geometry outside the view.
- The timing profile targets 72 simulation updates per second with interpolation off. The Steam Frame profile uses the full configured eye scale. The comparison laps used 2160 × 2160 pixels per eye and native AA mode 1.
- During a race, hold one grip, swing forward or backward and release to throw a compatible item. The D-pad remains available. Hub and menu navigation stay separate from race-only throw commands.
- Build 46 carries forward the larger shutdown journal from 45. In-game Quit gives the most complete report. The journal improvement is independent of rendering speed.

## What the measurements mean

Our Arcade Cortex Castle comparison used seven opponents and one completed lap per build.

| Build | Submitted stereo pairs/s | Mean interval | Game clock |
|---|---:|---:|---:|
| 30 | 39.94 | 25.04 ms | 100.00% |
| 42 | 43.85 | 22.80 ms | 99.95% |
| 45 | 37.70 | 26.53 ms | 100.05% |

A game clock near 100% means the race can run at the intended speed while motion still looks choppy. At 72 Hz a new stereo pair is due every 13.89 ms. Even build 42 averaged 35.91 pairs/s in the heaviest sampled sections. These are application submissions from individual runs. Headset display counters were unavailable. Your results can vary with the course, device state and recording load.

We kept the build 42 animation reader for 46 after build 45 ran slower in this test. Build 46 uses the same projection math with more work resolved at compile time. The ARM64 threading and Vulkan quad-view experiments are separate laboratory tests. These downloads run Win32 through Proton. They do not enable a native ARM64 port, direct Vulkan gameplay, gaze tracking, quad-view foveation or DLSS.

## Help test

If comfortable, try one Arcade lap of Cortex Castle with seven CPU opponents. Watch the outside edges of the view, nearby racers, shadows, crates and signs during turns. Try a forward or backward throw. Quit in game after the lap and tell us which build, headset refresh rate and compatibility settings you used, whether you were recording, and where motion became rough. Reports from other tracks are welcome too.

[Send feedback on GitHub](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/issues). Please redact personal paths and identifiers before sharing logs. No reports are uploaded automatically.

## Files and credits

Verify the downloaded files against [SHA256SUMS.txt](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/SHA256SUMS.txt). For the complete corresponding source for both variants, use [ctr-vr-v0.3.2-frame-beta.1-source.zip](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/ctr-vr-v0.3.2-frame-beta.1-source.zip). The automatic GitHub source links contain release documentation only. [Credits and licenses](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/CREDITS-AND-LICENSES.md) accompany the downloads.

Thank you for playing, testing and sharing this with me. Have fun out there! 💖
