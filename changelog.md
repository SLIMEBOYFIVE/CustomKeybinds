## v2.3.0 (2.2091 port)
- Target Geode 6.0.0+ and Geometry Dash 2.2091 (Windows, macOS, iOS, Android)
- Changed mod ID to `slimeboyfive.custom-keybinds` to avoid clashing with the official mod
- Updated description / links for the community port
- Source based on official v2.2.2 (Geode Team)

> This is an unofficial port. Test on your device. Official Geode Team may release an update later.

## v2.2.2
- Revert touch trigger fix due to users prefering the old behavior
  - Do note that this is technically a deviation from vanilla behavior, which does not allow secondary keys to be registered while a key is already held for the same player (you can try this yourself with W and Space with the mod disabled).

## v2.2.1
- Increase jump priority above platformer move again

## v2.2.0
- Add secondary controller defaults for P2 binds to match vanilla
- Fix editor unpause crash on macOS
- Fix touch triggers incorrectly getting registered multiple times for the same player
- Fix player keybinds not working properly in the editor

## v2.1.0
- Add Popup/IME check to Editor
  - This fixes keybinds falling through popups
- Fix missing Backspace default keybind for Delete Selected
- Increase Jump keybind priority so it works even when it overlaps with other keybinds

## v2.0.0
 - Keybinds are now handled inside Geode itself, so this mod's purpose has been changed to simply be about adding customization for vanilla GD keybindings. As such, the API for this mod has been removed :)

## Earlier versions
See the original repository for full history: https://github.com/geode-sdk/CustomKeybinds
