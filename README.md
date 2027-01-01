# CTR VR

> [!WARNING]
> **Download CTR VR only from [my official GitHub releases](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases).**
>
> I've received reports that third-party copies of my mods may contain malware or phishing links. I haven't independently verified those reports. If you downloaded a copy elsewhere, please don't run it. Get a fresh copy from **github.com/CR4zyHoBb1T52P1Ck/CTR-VR** and avoid sign-in prompts from mirrors or repacks. Please be careful, everyone. Thank you for looking out for each other. 💖

An unofficial VR mod for Crash Team Racing: Turbocharged with stereo racing, configurable driving controls, Photo mode and Creator recording tools.

## Download

- **Windows or Steam Frame streaming from a PC** — [Download v0.3.1 for Windows](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.1/ctr-vr-v0.3.1-windows-x86.zip). You need your own compatible raw NTSC-U disc BIN. [Install and preserve progress](#install-and-preserve-progress).
- **Playing locally on Steam Frame** — [Read the Frame guide first](docs/FRAME_BETA_INSTALL.md). This Proton beta updates a working local VR installation. Choose **one** [Frame build](#steam-frame-standalone-beta). Build 42 has headset test results. Build 46 still needs headset testing.

Back up your existing setup before updating. The source ZIPs are for building the mod.

## Windows PCVR

**v0.3.1 - Theatre and Creator Studio** is available. Download the
[Windows package and complete matching source](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/tag/v0.3.1),
read the [release notes](docs/RELEASE_v0.3.1.md), [Theatre/Photo controls](docs/THEATRE_CONTROLS.md)
and [launcher guide](docs/DESKTOP_LAUNCHER.md).

The final defaults patch includes the owner-approved Kart-relative REC placement,
verified in hubs and races. New installations receive it; existing saved layouts
remain authoritative. [Build and artifact verification](releases/v0.3.1/BUILD-VERIFICATION.json).

Record a race take, pause to save it, then open it in the launcher Theatre library.
Film using free/player cameras, a desktop gamepad or the **head/hand-tracked PC VR
viewfinder**. Scrub, reverse, mark In/Out, save shots/bookmarks and export clean
silent **landscape or phone-portrait MP4 clips**, up to 30 minutes within resource
limits. The takes retain observed draws, not a deterministic game-state simulation;
audio and unseen objects/effects may be absent. **30 fps is a workload-dependent
target**, not a locked distinct-frame-rate promise.

This milestone also adds interactive grabbable mod/Photo/Viewer panels, pointer
and hover explanations, a frozen **REC laser editor** with Kart/Head/World anchors,
controller-first take recording, portrait Photo/Creator output and three more
Photo looks. Creator Chase/PiP retains free position/scale, role swap and Gold or
Classic framing. In OBS record **CTR VR Capture**, not the headset mirror.

**90 Hz is the default/reference. Developer headset testing covers 80/90/120 Hz;
144 Hz remains EXPERIMENTAL.** Set headset Hz before launch and follow the
[refresh guide](docs/FRAME_RATE_GUIDE.md). Heavy races, Creator Capture and OBS can
still cause slowdowns; this release does not claim that all timing issues are fixed.
For standalone Steam Frame, use the separate 72 Hz beta profile below.

Earlier working releases remain available as rollback. Full custom eight-racer
tracks, complete Garage, multiplayer and genuine game-state/audio replay remain
[roadmap work](docs/PUBLIC_ROADMAP.md), separate from the useful Theatre tools now shipped.

## Steam Frame standalone beta

**[Early Release – Pre-1.0 Standalone Build Beta Test](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/tag/v0.3.2-frame-beta.1)** • v0.3.2-frame-beta.1

Standalone work has resumed. Play locally through Proton with PC streaming off.
This update requires your own game data and an existing compatible VR setup.
Read the [installation and rollback guide](docs/FRAME_BETA_INSTALL.md) before copying files.

- [Build 46](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/ctr-vr-v0.3.2-frame-beta.1-build-46.zip) is the new projection candidate. Headset validation is pending.
- [Build 42](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/download/v0.3.2-frame-beta.1/ctr-vr-v0.3.2-frame-beta.1-build-42.zip) is the headset-tested fallback. It averaged 43.85 submitted stereo pairs/s in one Cortex Castle lap at a 72 Hz target.

The game can run at normal speed while the picture is still choppy. **Native 72 Hz remains a goal.**
See the [test notes and performance figures](docs/RELEASE_v0.3.2-frame-beta.1.md) and [matching source](SOURCE.md).
The [November preview](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/tag/v0.3.2-frame-preview.1) and stable PC releases remain available.

## Play your way

- Theatre library, free/player cameras, tracked head/hand filming, ranges/bookmarks/shots and clean MP4 export.
- Interactive Photo/Viewer tools, ten looks and wide/portrait PNGs.
- Stereo Adventure tracks, hubs and supported arenas; tracked native menus, results and supported cutscenes where appropriate.
- First- or third-person camera, recentering, comfort options and saved layouts.
- Valve Index thumbstick, hand-position and one/two-handed virtual-wheel driving, calibration, remappable buttons and directional item gestures.
- VR or headset-free flatscreen play with native keyboard/gamepad and calibrated wheels.
- Landscape Chase recording and freely positioned/scaled/swappable Gold-or-Classic PiP, with independent main recording HUD/status.
- Original-art/text/hidden HUD, 25 grouped widgets and paused placement tools.
- Player launcher with controls, selective preferences, Support, feature catalog, reviewed changelog, optional reviewed feedback and adjustable rendered homage background.

Chase/PiP, Photo, Theatre, menus and the final REC editor have owner acceptance on
their tested paths. Developer use covers Windows / Index and Frame PC streaming,
with gamepad/keyboard and prior G920 coverage. Quest 3 PC/SteamVR compatibility has
**community reports**, distinct from developer hardware testing. Broader hardware
and every control combination are not certified. No standalone headset installer
is included: the maintainer's preserved Frame flatscreen/Proton installation is
accepted locally, while standalone VR is separate and experimental.

Wheel steering + gesture attacks retains hardware-gated AUTO and saved options;
gamepad/wheel directional D-pad throws remain available. Force feedback and
progressive pedals remain experimental, optional and OFF by default, with broad
wheel/feel acceptance deferred. The loaded kart/driver viewer is distinct from a
complete 3D Garage. See the release notes for scope and limitations.

## Install and preserve progress

**Windows only.** For local Steam Frame updates, follow the [Frame installation and rollback guide](docs/FRAME_BETA_INSTALL.md).

Use the versioned Windows ZIP in a **new writable folder**, keep all files together, and verify its SHA-256 against the matching checksum file. Open **CTR VR Launcher.exe**, add your own compatible raw NTSC-U disc BIN, connect the headset/controllers, and choose **Play in VR** or **Flatscreen**. No retail game data or personal saves are included. The first-launch headset guide explains controls.

Index right thumbstick **click** is Start/pause; left thumbstick **click** pauses and opens VR settings. Quick Access has hand calibration, grip-status visibility and Wheel Steering + Gesture Attacks (multi controller input). The launcher Controls page lists tested and untested input paths. Clutch-pedal/button reverse is separate from wheel D-pad weapons. Select other raw SDL wheels under Input Devices; device changes require fresh calibration and mapping. Launcher Appearance is collapsed at the bottom of Customize and ignores mouse-wheel opacity changes. See the [controls reference](docs/RELEASE_v0.1.0.md#essential-controls).

Back up the old folder with the game/launcher closed before updating. Move your own memory cards/settings selectively; keep new binaries, manifests, bindings and default configuration together. Follow the [update/rollback steps](docs/RELEASE_v0.3.1.md#preserve-verify-and-build).

## Build, credits and feedback

The matching source ZIP includes patched Turbocharged sources, the VR bridge, launcher/tooling, pinned OpenVR SDK and vendored SDL. Follow the [source-build instructions](docs/BUILD_RELEASE_SOURCE.md). Retail data is not needed for compilation/CPU checks. Byte-for-byte reproducibility is not claimed.

Launcher/tooling uses MIT terms; the native integration is GPL-3.0-or-later. Dependencies and artwork retain their own notices. Read the [credits and license inventory](docs/RELEASE_CREDITS.md) and included full texts. This free unofficial project has no affiliation or endorsement by the original game's owners, the Turbocharged team or Valve.

Use Feedback to preview/export an allowlisted summary and deliberately open a GitHub issue draft. There is no automatic upload, token storage or report-to-code automation. External testing evidence is reviewed with the owner before acting; see [community feedback boundaries](docs/COMMUNITY_FEEDBACK.md).

[Support Devon](https://ko-fi.com/devdoesdevthings) · [Project and issues](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR) · [Proposed updates](docs/PUBLIC_ROADMAP.md)

## Release repository

This public repository contains reviewed player documentation and release
records. For development, get the matching source ZIP from the release assets. GitHub's automatic source-code archives contain only this
documentation tree; see [complete corresponding source](SOURCE.md).
