# V-Aerial

**Use your own video as a macOS Aerial screen saver, without renaming files in Finder.**

Apple only lets you pick its own Aerial videos. V-Aerial is a small Swift app that swaps one of Apple's downloaded Aerials for your video, safely and reversibly, in a few clicks.

> **Experimental.** This relies on undocumented folders and file attributes that Apple can change in any macOS update. Tested on one Apple silicon Mac running macOS Golden Gate 27.3. It uses the Aerial folder layout that community guides describe for macOS Tahoe, so it may work there too, but I haven't tested it.

<!-- Add a screenshot or short demo GIF of the app here -->

## Features
- Pick any video; it is converted to the format Aerials use (silent HEVC `.mov`).
- **Trim slider** in whole seconds, capped at your video's real length.
- **Auto-detects** the Aerial you currently use, so there is no need to know which file to replace. You can still choose another one.
- **Backs up** Apple's original before overwriting, with a one-click **Restore original**.
- Restarts the wallpaper service so changes show up without logging out.

## Requirements
- A Mac running macOS Golden Gate 27 (tested) or Tahoe (untested), with Xcode or the Command Line Tools (`xcode-select --install`)
- At least one Aerial downloaded in System Settings

## Install (DMG)
1. Download `V-Aerial-<version>.dmg` from the **Releases** page and open it.
2. Drag **V-Aerial** into **Applications**.
3. The first launch is blocked unless the app is notarized by Apple. If you see a warning that V-Aerial can't be verified:
   - Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to V-Aerial, then confirm.
   - Or run `xattr -dr com.apple.quarantine /Applications/V-Aerial.app` in Terminal and open it again.
4. If the app reports "Operation not permitted", add it under **System Settings > Privacy & Security > Full Disk Access**, then reopen it.

## Build the DMG yourself
```
bash scripts/build-dmg.sh
```
The DMG appears in `.build/package/`. Set `BUNDLE_ID` to your own identifier first (see the top of the script).
- `UNIVERSAL=1` also builds for Intel Macs.
- `SIGN_IDENTITY="Developer ID Application: ..."` signs with an Apple Developer ID, and adding `NOTARY_PROFILE=<profile>` notarizes it so other Macs open it without a warning. Both need a paid Apple Developer account.
- The app icon is built from the PNGs in `Packaging/AppIcon.iconset`. Replace them (or drop in your own `Packaging/AppIcon.icns`) to change it.

## Run from source
1. In **System Settings > Wallpaper** (or **Screen Saver**), pick an Aerial and let it finish downloading. Make it the one you want to replace.
2. In Terminal:
   ```
   git clone https://github.com/<your-username>/V-Aerial.git
   cd V-Aerial
   swift run
   ```
   You can also open `Package.swift` in Xcode and press Run.
3. In the app: **Choose…** a video, adjust the length slider, check the detected wallpaper, then press **Apply**.
4. Test it: System Settings > Screen Saver > Preview, or run `open -a ScreenSaverEngine`.

Keep the Terminal window open while the app runs. Closing it quits the app.

## Undo
- Press **Restore original** in the app, or
- In System Settings > Wallpaper, re-download the Aerial. Backups are kept in `~/Library/Application Support/V-Aerial/backups/`.

## How it works
1. **Convert.** AVFoundation builds a video-only composition (no audio), trims it, and exports an HEVC `.mov`.
2. **Detect.** It reads `~/Library/Application Support/com.apple.wallpaper/Store/Index.plist` (read-only) to find which Aerial is selected. Each Aerial's video is named `<assetID>.mov`.
3. **Swap.** It backs up the original in `~/Library/Application Support/com.apple.wallpaper/aerials/videos/`, replaces it with your video and **copies the original's extended attributes** onto the new file.
4. **Reload.** It runs `killall WallpaperAgent` so macOS picks up the change.

### Why copy the extended attributes?
The manual method (rename your video to the Aerial's name in Finder) can look fine at first. In my testing, my video played once and then macOS switched back to the real Aerial. Apple's Aerial files carry hidden download attributes (such as a source URL and a version tag) that macOS appears to check, and a plain rename or replace drops them. Copying the original's attributes onto the new file fixed it: the video then looped as expected, without repeating the clip inside the file. I haven't proven that this is the only factor, so treat it as a finding, not a guarantee.

## Limitations
- Works only on macOS versions that store Aerials in the folder above (tested on Golden Gate 27.3; Tahoe is likely the same but untested). Sonoma and Sequoia use a different layout and aren't supported.
- macOS updates may re-download or reset Aerials. Re-apply your video if that happens.
- It replaces an existing Aerial rather than adding a new entry in the picker.
- On my Mac, stopping a preview within a few seconds and starting another could show a black screen in System Settings' Preview. The app's **Preview screen saver** button restarts the wallpaper service first to avoid this. The cause isn't fully understood.
- Not signed or notarized, and it can't go on the Mac App Store because it writes to system-managed folders.
- If the app reports "Operation not permitted", give Terminal (or Xcode) **Full Disk Access** in System Settings > Privacy & Security.

## Alternatives
- [Backdrop](https://cinnamon.software) is a polished paid app.
- [LivePaper](https://github.com/Raunik2/LivePaper) is open source, with live desktop and lock screen video.
- The manual method: rename your video to match an Aerial in `~/Library/Application Support/com.apple.wallpaper/aerials/videos/`.

V-Aerial aims to be the smallest safe option: one window, automatic detection, and a backup you can restore.

## Project structure
```
Sources/V-Aerial/
  App.swift          App entry point
  ContentView.swift  SwiftUI interface
  Converter.swift    Video conversion and trimming
  AerialStore.swift  Finding, replacing and restoring Aerials
Packaging/Info.plist  App metadata template
Packaging/AppIcon.iconset  App icon images
scripts/build-dmg.sh  Builds the .app and the DMG
```

## Disclaimer
This tool modifies files in a folder Apple does not document. Use it at your own risk. Not affiliated with Apple Inc. Respect the copyright of any video you use.

## Credits
Approach informed by community write-ups of the Aerial file layout and by the open-source LivePaper and StayLive projects.

## License
MIT. See [LICENSE](LICENSE).
