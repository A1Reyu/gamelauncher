# Game Launcher Pro: Root Game Booster, Game Mode & In-Game HUD for Android

**Developer: A1Reyu**

Game Launcher Pro is a root game launcher and game booster for Android. A small Magisk / KernelSU / APatch module detects your games, and a gaming app gives you a floating in-game HUD with performance mode, Do Not Disturb, call blocker, refresh rate lock (60 / 90 / 120 Hz), bypass charging, FPS counter, screenshot, screen recorder and more.

It is built for people who want a "game mode" with real root control: CPU governor profiles, notification and call blocking, charging control and live phone temperature, all in one black and blue gaming interface.

> Keywords: game launcher, game booster, game mode, root game mode, Magisk module, KernelSU module, APatch module, CPU governor, performance mode, bypass charging, FPS counter, in-game overlay, game HUD, screen recorder, DND while gaming, 120Hz lock, Xiaomi, A1Reyu.

---

## Highlights

- Automatic game mode: the service starts when a selected game opens and stops when it closes. Every setting is restored afterwards.
- Game-corner style HUD in landscape: two scrollable button wings, an info bar (FPS, RAM, temperature, ping, CPU speed), brightness and volume sliders, clock and battery.
- Root performance profiles through the CPU governor: Power saving, Normal and Performance.
- Bypass charging through `input_suspend` and other charging files, verified on the device. It tells you if the phone really runs from the charger or only from the battery.
- Options your phone cannot do are dimmed, with the reason shown when you tap them.
- Black, blue and white interface in the app, in the floating HUD and in the module WebUI.

## Features

### Game session
| Feature | What it does |
| --- | --- |
| Game detection | Starts game mode for the games you choose and ends it when you leave the game, lock the screen or the game closes |
| Clean background apps | Closes apps you installed so the game gets more free memory (with a whitelist) |
| Do Not Disturb | Silences notifications and pop-ups while keeping game audio and the volume keys working |
| Silent mode | Mutes the ringer and vibration during the game |
| Call handling | Allow, mute ringtone, auto reject, reject and send SMS, or contacts only |
| Safe restore | Settings come back after the game, even after a crash, a reboot or a screen-off |

### Performance and power
| Feature | What it does |
| --- | --- |
| Performance mode | Power saving, Normal or Performance by setting the CPU governor with root |
| Refresh rate | Lock the screen to Auto, 60, 90 or 120 Hz while gaming |
| Bypass charging | Stops battery charging while you play (uses `input_suspend` first, then other nodes) and shows whether the battery is idle or in use |
| Quick Boost | Frees memory and drops caches |
| Quick presets | Battery saver, Balanced and Max performance in one tap |

### In-game HUD and tools
| Feature | What it does |
| --- | --- |
| Floating bubble | A round button over the game that opens the HUD (landscape) or a tabbed panel (portrait) |
| FPS counter | Frames per second over the game, with temperature, RAM, ping and CPU speed if you want |
| Crosshair | An aiming mark in the exact middle of the screen with three styles |
| Screenshot | Uses the screenshot built into the system, with a root fallback |
| Screen recorder | Uses the screen recorder built into the system, plus a root recorder (video only) |
| Phone temperature | CPU, GPU, battery and phone body temperature from the thermal sensors |
| Network | Wi-Fi, mobile data, SIM for mobile data, DNS tuner and cast |
| Display | Brightness, auto brightness lock, rotation lock, show taps and touch enhancer |
| Floating apps | Open chosen apps in a small floating window over the game (needs freeform windows) |

### System integration
- The module bundles the app as a system app with a privileged permission allowlist, default permissions, a power-save allowlist and the app dex files.
- A WebUI inside the module manager controls the main settings without opening the app.
- A Diagnostics button collects everything needed to find a problem. Copy it and send it.

## Requirements

- A rooted Android phone (Android 8.0 or newer) with **Magisk, KernelSU or APatch**.
- Overlay permission ("display over other apps") for the floating HUD.
- Developed on a Xiaomi Mi 11X running a custom Android 17 ROM. Other phones can differ, especially for bypass charging, refresh rates and the CPU governor. Anything your phone cannot do is dimmed in the app.

## Download and install

1. Open the **Releases** page of this repository and download `GameLauncher-Module.zip` from the latest build. The app is inside the module.
2. If an older Game Launcher app is installed, uninstall it first.
3. Flash `GameLauncher-Module.zip` in Magisk, KernelSU or APatch, then reboot.
4. Open the **Game Launcher** app once and grant root.
5. Open the **Games** tab, choose your games and allow "display over other apps" in the **System** tab.
6. Start a game. Tap the round **G** button to open the HUD.

`GameLauncher.apk` in the same release is only for people who do not want the system app install.

If the phone does not boot after flashing, disable the module from recovery or safe mode.

## Build it yourself (no computer needed)

The project builds in the cloud with GitHub Actions.

1. Upload `GameLauncher-App-Source.zip` and `.github/workflows/build.yml` to your repository.
2. Open the **Actions** tab. The build starts by itself (or press **Run workflow**).
3. When it finishes, open **Releases** and download `GameLauncher-Module.zip` and `GameLauncher.apk`.

The workflow checks the module scripts, builds the app, bundles the dex files and the app into the module and publishes a release.

## Using it

| App tab | What is inside |
| --- | --- |
| Control | Do Not Disturb, silent mode, bypass charging, performance mode, refresh rate |
| Games | Game list, clean background apps, floating apps |
| Calls | Call handling and the SMS reply text |
| Display | Game brightness, FPS counter, info monitor, crosshair |
| Tools | Phone temperature, screenshot and recording, Wi-Fi, mobile data and SIM |
| System | Floating panel, service control, diagnostics, about |

## Troubleshooting and FAQ

**The HUD or the floating button does not show.** Allow "display over other apps" in the System tab and make sure the game is in the Games list.

**Bypass charging says "not supported".** Your phone has no charging-control file that the module knows. Open Diagnostics and send the "battery files on this phone" section. You can also set `bypass_node`, `bypass_on` and `bypass_off` in `/data/adb/gamelauncher/config.conf`.

**Bypass charging says "phone runs on battery".** On some phones the charging file only stops charging, so the phone runs from the battery. The status tells you which case you have.

**FPS or temperature shows `--`.** Open Diagnostics, copy it and send it. It shows which layer or sensor was found.

**Floating apps open in full screen.** Your ROM needs freeform window support. Use "Enable freeform windows" in the Games tab and restart the phone once.

**Do Not Disturb stays on after the game.** Update to the latest module. Settings from an unfinished game are now restored at the next start.

## Search keywords

`game launcher` `game booster` `game mode` `root` `magisk module` `kernelsu module` `apatch module` `cpu governor` `performance mode` `bypass charging` `input_suspend` `fps counter` `game overlay` `in-game hud` `screen recorder` `do not disturb` `120hz` `refresh rate lock` `android gaming` `pubg` `bgmi` `mi 11x`

Suggested GitHub topics: `game-launcher`, `game-booster`, `game-mode`, `magisk-module`, `kernelsu`, `apatch`, `android`, `root`, `cpu-governor`, `bypass-charging`, `fps-counter`, `game-overlay`, `performance`.

## Hinglish mein

Ye ek **root game launcher aur game booster** hai Android ke liye. Game kholte hi game mode apne aap chalu ho jata hai: DND, call block, 60/90/120 Hz refresh rate, CPU performance mode, bypass charging, FPS counter, screenshot aur screen recording. Game band karte hi sab kuch pehle jaisa ho jata hai. Magisk, KernelSU ya APatch chahiye.

## Credits

Developed by **A1Reyu**.
