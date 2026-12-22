# Kingdom Hearts VR

Play **Kingdom Hearts Final Mix** (from KINGDOM HEARTS HD 1.5+2.5 ReMIX on Steam) in first-person VR.

This is an early version of a fan mod. Expect rough edges.

## You need
- A Windows 10 or 11 PC and a VR headset that works with it
- [KINGDOM HEARTS HD 1.5+2.5 ReMIX on Steam](https://store.steampowered.com/app/2552430/), installed
- SteamVR, Virtual Desktop or Meta Quest Link

## How to play
1. Download **Kingdom Hearts VR.exe** from the [latest release](../../releases/latest).
2. Open it and choose **Set up VR**.
3. Connect your headset, then choose **Play in VR**.

Windows may say "Windows protected your PC", because the app is not signed. Choose **More info**, then **Run anyway**.

## Good to know
- Starting the game from Steam still plays the normal game. VR only starts from this launcher.
- **Settings** has turn speed, first or third person, HUD size, a stream window for OBS and more. The stream window is on from the start: in OBS, add a Window Capture of **Kingdom Hearts VR - Spectator**, or turn it off in **Settings, Stream Window** to save graphics power. Changes count the next time you play.
- **Settings, Launcher, Uninstall** takes the mod out and puts back anything it replaced.
- The launcher asks GitHub for the newest version when it opens. You can turn that off in **Settings, Launcher**.
- **Keyblade effect**: the original Keyblade's summon sound and the ribbons in its effect come from your own Kingdom Hearts II, which is part of the same collection. During **Set up VR**, Kingdom Hearts II opens minimized for a few seconds and closes by itself. This happens once. If it doesn't work, you get an effect from Kingdom Hearts 1 instead.
- **HD Assets** (optional): with Kingdom Hearts III from Steam on the same PC, the launcher takes its HD Keyblade and summon effect from your own copy. This happens during **Set up VR**, or when you choose **HD Assets**. You can switch it off there or in the game's VR menu. The Kingdom Hearts III folder is only read, never changed. With it, the original Keyblade gets the same big effect. Without it you get the original Keyblade with a glow made for this mod.
- **Launcher artwork** (optional): press Get Launcher Artwork, download `Launcher Artwork.zip` from the page that opens, then press Locate Launcher Zip. In Settings you can also pick a zip or folder with your own `light.png` (background) and `logo.png` (the picture that fills up). You do this once. Updates leave your artwork alone.
- Saves are the game's own saves, shared with the normal game.
- Something wrong? Choose **Log files** in the launcher and attach `KHVR_log.txt` to an issue. The log can contain folder names from your PC.

## Headsets and controllers
- The launcher uses SteamVR if it is running, otherwise Virtual Desktop or Quest Link, whichever has your headset. To choose yourself, open **Settings, Headset App**.
- Tested on a Quest 3 with its own controllers, through SteamVR. Virtual Desktop without SteamVR, Quest Link and other headsets have not been tested with this launcher yet.
- The mod is made for Quest (Touch) controllers. SteamVR translates for many others, such as Index, Pico and PS VR2, but nobody has tested those yet. Vive wands and older Windows Mixed Reality controllers have too few buttons for now.

VR mod by MikeyCslt ([Twitch](https://www.twitch.tv/mikeycslt), [X](https://x.com/MikeyCslt)) and Claude.

Free fan project, not affiliated with or endorsed by Square Enix or Disney. No game files are included: you need your own copy of the game.
Includes the Khronos OpenXR loader (Apache License 2.0).
Menu font: [KHMenu](https://www.dafont.com/khmenu.font) by Televo.
