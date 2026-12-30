# Golden Horizon Tour - voice plugin for American Truck Simulator

Free voice plugin for the Steam Workshop mod **Golden Horizon - Voiced Guided Tour** ([Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3865843170)).

You need both: the Workshop mod puts the job and the passengers in the game, this plugin gives them a voice.

## Download

Open **Releases** on the right and download the `GoldenHorizonTour_VoicePlugin` zip of the latest version (about 45 MB).
Do not use the green "Code" button: it does not contain the plugin.

## Install

1. Close the game.
2. Unzip the whole archive into any folder.
3. Double click `Install.bat`. It finds the game and copies the plugin into its `plugins` folder.
4. Start the game and click OK when it says it is using advanced SDK features. Every SDK plugin gets this message.

Windows may ask for confirmation, because `Install.bat` is a script downloaded from the internet. If you would rather not run it, copy the two items inside the `plugin` folder (`golden_horizon_tour.dll` and the folder `golden_horizon_tour`) into:

```
<Steam library>\steamapps\common\American Truck Simulator\bin\win_x64\plugins
```

**Update:** run the new `Install.bat`. **Remove:** run `Uninstall.bat`, or delete those two items.

## What it does

While you drive the Golden Horizon tour, it plays the recorded voices of the guide and the two tourists, following where you are and how you drive. Outside that tour it stays silent.

## What it does not do

- It does not go online.
- It does not change your save files, your profile or your game settings.
- It does not read your keyboard and it does not start other programs.

It reads its own files, and it writes a log and its own notes in `Documents\American Truck Simulator\golden_horizon_tour`.

The DLL is not digitally signed, so some antivirus programs may be suspicious of it. The SHA-256 of the zip is on the release page. If your antivirus complains, please open an issue and say which one.

## Requirements

- American Truck Simulator 1.62, Windows, 64 bit
- "Road Trip: Ford" or "Road Trip: RAM & Dodge"
- English voices, no on-screen text

## If you hear nothing

- `golden_horizon_tour\audio` in the plugins folder must hold 827 files.
- The voices use the default Windows audio device, at the Windows volume. The volume sliders of the game do not change them.
- Look at `Documents\American Truck Simulator\golden_horizon_tour\golden_horizon_tour.log`, or attach it to an issue.

## License

Free for personal use with the Workshop mod. Please do not re-upload it or reuse the voice files: see [LICENSE.txt](LICENSE.txt). The source code is not published.
All voices are synthetic (AI text-to-speech), for use inside this mod only.
Unofficial fan-made add-on, not made or endorsed by SCS Software.
