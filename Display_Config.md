<img width="402" height="732" alt="image" src="https://github.com/user-attachments/assets/2e1b42cd-5ccf-44c7-9396-f1617098cf5a" />

# Installation
* Download the zip from https://github.com/domsleee/SS-Dat-Info/releases/latest
* Extract into `Supreme` folder
* When running `supreme.exe`, the launcher will show up
* (Optional) For `Use 4x Fonts`: An external download of [4xFonts.zip](https://github.com/domsleee/SS-Dat-Info/releases/download/0.3.2/4xFonts.zip) is required.
* (Optional) For `SupremeDemo`, rename `Display_Config.exe` to `Demo_Display_Config.exe`.

# Features
* Convenient place to configure hidden graphics settings of the game (e.g. render distance, ground detail, ghost player)
* More resolution options for OpenGL (e.g. 4k)
* Modifications "Trainer Options" that add functionality to the game using hooks

## `✅ Custom controls` checkbox

All of these additional controls work when playing the level, and not in the pause menu.

| Control              | Action                                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| <kbd>m</kbd>         | Toggle music                                                            |
| <kbd>Shift + m</kbd> | Toggle game sounds                                                      |
| <kbd>F7</kbd>        | Go to replay camera in player POV. It's a work in progress.<sup>1</sup> |
| <kbd>g</kbd>         | Toggle ghost opacity. Requires pause > restart to see changes.          |

1.  It's the same as <kbd>ori</kbd> + <kbd>aja</kbd> + <kbd>F6</kbd> + <kbd>r</kbd> + <kbd>c</kbd>, but without activating those cheats. It's a work in progress to remove the captions.

It also impacts <kbd>aja</kbd> + <kbd>s</kbd> functionality. Instead of saving as `Replay.dat`, it will save with a timestamp, for example, `2025-08-15-211910-Replay.dat`.

# Credits
* Thanks to the [USSHF discord](https://discord.com/channels/1305842972126085141/1334759048125485087) for identifying problems and having many suggestions on how to improve this 💪
* Code from [AlphaYellowWidescreenFixes](https://github.com/alphayellow1/AlphaYellowWidescreenFixes/blob/ab93bd40ce73caf984646fef93362e4603b66d88/source/fixes/SupremeSnowboardingFOVFix/dllmain.cpp#L1) was used for the `Change FOV` option

# Screenshots
## Original font vs 4x font, 1600x1200 (Time Attack)
<img src="https://github.com/user-attachments/assets/e9617eab-134f-4586-b790-7e78e73c73ca" width=600>

## Widescreen with 16:9 FOV, 4x fonts and opaque ghosts (Time Attack)
<img src="https://github.com/user-attachments/assets/a54b0b96-2321-457d-a37d-b5195607d52b" width=720>


