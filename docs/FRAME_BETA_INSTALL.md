# Steam Frame standalone beta installation

## Before changing files

Use a working local standalone VR installation with your own legally obtained compatible game data. New users can refer to the [stable Windows package](https://github.com/CR4zyHoBb1T52P1Ck/CTR-VR/releases/tag/v0.3.1) for game-data preparation. A clean-device SteamOS setup is still unverified. This update assumes the game already starts through Proton and Steam recognizes the separate non-Steam entry as a VR title. It does not install Steam software or configure the headset for you.

Quit CTR, including its Proton process, before replacing files. Keep the Windows PC VR installation and the flatscreen shortcut separate. If shortcuts share a game directory, changing its executable affects both. Prefer a dedicated standalone VR mod folder with your usual game-data arrangement. Back up the executable, openvr_api.dll, input directory, CTR-Frame-Trial.txt if present, Steam launch options and your personal settings and saves. Record whether the marker file was originally absent.

## Install one build

1. Verify the ZIP against SHA256SUMS.txt. Extract it into a new folder on Frame. Do not merge the two downloaded packages.
2. Open a terminal in the extracted directory. Run the following with Python 3.9 or newer.

       python3 Frame-Profile-Tool.py --check

3. After a match, copy the **contents** of overlay into the existing game directory. CTR-VR.exe, openvr_api.dll and CTR-Frame-Trial.txt should sit side by side, with the JSON files under input. Keep the marker's original line ending. The marker selects the renderer for the matching executable. A missing or altered file may silently select a different path. Leave game data, settings and saves in place.
4. Verify the copy, replacing the example path with your game directory.

       python3 Frame-Profile-Tool.py --check --game-dir "/path/to/your/game"

5. From the same extracted directory run the following.

       python3 Frame-Profile-Tool.py

   Copy the single printed line beginning with env into the VR shortcut’s Launch Options, replacing previous options. Keep the target set to CTR-VR.exe and Start In set to its directory. Retain your working Proton compatibility selection and VR flag. The helper reads files and prints settings. It never edits Steam, starts a game or contacts a device. Keep the generated launch options private because they contain your home directory.

6. Choose 72 Hz on the headset. Disconnect PC streaming, return to local Steam Home and start the VR entry. This beta bypasses the stable desktop launcher manifest. Keep that launcher pointed at its own stable installation.

## Controls, reports and recovery

Use in-game Quit when possible. Steam Stop is available if needed and may result in an incomplete report. In a race hold a grip, swing in the intended direction and release. Try both directions with suitable items. The last test of build 45 registered five backward throws. Forward gestures and the new build need more testing.

The profile uses Desktop/CTR VR CAPTURES under your home directory through the Proton Z drive. Capture and encoding features may need additional setup and testing. Check desktop storage before a long recording.

Local reports in the game's working folder include frame-vr-perf-100-result.json, frame-vr-perf-100-progress.jsonl and frame-vr-perf-100-lifecycle.jsonl. The smaller build 42 journal may stop adding events once it reaches about 64 KiB. Build 46 allows nearly 4 MiB. Preserve earlier logs before testing again. Review and redact any evidence you share.

To change builds, close CTR and repeat the steps with the complete other overlay and its profile. To undo this update, close CTR and restore your own backed-up files and launch options. If there was no marker previously, remove only the marker introduced by this overlay. Leave newer saves and settings alone unless you explicitly wish to restore them.
