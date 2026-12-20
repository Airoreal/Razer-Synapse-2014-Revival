# Razer Synapse Revival

A private, unofficial reconstruction of the look and basic features of **Razer Synapse 2.0** (2014) for older Razer mice
(Abyssus 2014, DeathAdder 2013, Taipan, Orochi 2013, Imperator, Ouroboros, Mamba 2012, Naga, Naga Hex and others).
It works offline: no login and no cloud sync. The address in the header (`razersynapserevival1@airo.pl`) is decoration only.

> This project is not affiliated with or endorsed by Razer Inc. "Razer" and the Razer logo are trademarks of Razer Inc.
> Created by Claude (Anthropic) and Airo.

## Status

The program has been tested manually by the project author. The scope of testing (operating system, mouse models) is not
listed here, so not every model in the table below is confirmed on real hardware.

| Area | State |
|---|---|
| Look (dark, chrome Synapse 2.0 theme) | done |
| Profiles (separate per mouse), saved settings, import/export | done |
| Button assignments and macros | implemented (mouse hook) |
| USB control of the mouse (DPI, polling rate, lighting) | implemented following the OpenRazer protocol; depends on the model |
| `Setup.exe` installer (NSIS) | Windows 8.1 and newer; Windows 7 SP1 with .NET 4.5+ may work, not officially supported |

USB IDs, DPI ranges and commands come from the [OpenRazer](https://github.com/openrazer/openrazer) project (the `razermouse_driver` kernel driver).
If a mouse is detected but does not respond, the status under its name shows "No response (see log)".
In that case, attach the `synapse.log` file to your bug report.

## Supported mice

The app shows only what a given mouse really has (for example, the Abyssus 2014 has no software DPI control, so that section is hidden).
The device bar at the bottom of the window lists the connected mice; the arrows and a click switch between them. Each mouse has its own profiles.

| Mouse | Key | USB PID | DPI | Lighting | Buttons (physical) |
|---|---|---|---|---|---|
| Razer Abyssus 2014 | `abyssus2014` | 0x0042 | fixed 3500 (no software DPI) | logo on/off | 3 |
| Razer Abyssus 1800 | `abyssus1800` | 0x0020 | 100-1800 | logo on/off | 3 |
| Razer DeathAdder 2013 | `deathadder2013` | 0x0037 | 100-6400 | logo + scroll: Static / Breathing / Blinking | 5 |
| Razer Taipan | `taipan` | 0x0034 | 100-8200 | logo, scroll on/off | 9 |
| Razer Orochi 2013 | `orochi2013` | 0x0039 | 100-6400 | scroll on/off | 7 |
| Razer Imperator 2012 | `imperator` | 0x002F | 100-6400 | logo, scroll on/off | 7 |
| Razer Ouroboros | `ouroboros` | 0x0032 | 100-8200 | scroll on/off | 8 |
| Razer Mamba 2012 (wired) | `mamba2012w` | 0x0024 | 100-6400 | scroll: Static / Spectrum | 7 |
| Razer Mamba 2012 (wireless) | `mamba2012wl` | 0x0025 | 100-6400 | scroll: Static / Spectrum | 7 |
| Razer Naga 2012 | `naga2012` | 0x002E | 100-5600 | logo, scroll, backlight on/off | 17 |
| Razer Naga 2014 | `naga2014` | 0x0040 | 100-8200 | logo, scroll, backlight on/off | 19 |
| Razer Naga Hex | `nagahex` | 0x0041 | 100-5600 | logo, scroll on/off | 7 |
| Razer Naga Hex (Red) | `nagahexred` | 0x0036 | 100-5600 | logo, scroll on/off | 7 |

Windows reports only 5 standard buttons (left, right, wheel click, side buttons 4 and 5), so only those can be reassigned.
Extra buttons (Naga, Taipan, etc.) behave according to the mouse's own hardware settings. Specifications and button counts
were collected from OpenRazer and from memory; they may differ from the real hardware, so treat them as needing verification.
Not every model is confirmed on a real device. Missing mice can be added in `DeviceInfo.Catalog()` in `src/Device.cs`.

## Features

- **MOUSE** tabs (CUSTOMIZE, PERFORMANCE, LIGHTING, CALIBRATION) and **MACROS**
- Profiles: select, add, delete, rename, link to a program (automatic switching), export/import (`.synapse`)
- DPI, X-Y sensitivity, sensitivity stages, acceleration, polling rate (125/500/1000 Hz), where the mouse supports them
- Assign functions to buttons: clicks, scrolling, DPI stage changes, keyboard shortcuts, launching programs, macros
- Logo, scroll wheel and backlight lighting, depending on the model
- Calibration: surface and lift-off distance are only stored in the profile (there is no documented hardware command)
- System tray icon, single instance, optional start with Windows (Settings)

Button assignments and acceleration are done in software and work only while the application is running.

## Installation

Run `Setup.exe` (wizard: install folder, desktop shortcut, Start Menu, uninstaller).
Requires Windows 8.1 or newer with .NET Framework 4.5+ (built into the system). Visual Studio is not needed.
Windows 7 SP1 requires installing .NET Framework 4.5 or newer manually (4.8 recommended); this setup is not officially supported.

Settings and profiles: `%APPDATA%\Razer\SynapseRevival\settings.xml`, log: `synapse.log` in the same folder (both are kept after uninstalling).

## Graphics

- Mouse pictures: `Assets/devices/<key>.png` (keys are in the table). Missing ones fall back to `generic.png`. Only the Abyssus 2014 picture is included.
- Menu next to the e-mail address → **Download original mouse images** downloads the official product pictures from `assets.razerzone.com`
  to `%APPDATA%\Razer\SynapseRevival\Assets\devices` (internet required; it depends on the Razer server being available).
  The images belong to Razer and are for personal use only. They are not included in this repository.
- Your own graphics: put files with the same names in `%APPDATA%\Razer\SynapseRevival\Assets` (they take precedence over the installed `Assets` folder),
  then choose **Reload graphics**. A photo with a white background can be turned into a transparent PNG with `tools/make_device_image.py`.
- Full file list: [`Assets/README.txt`](Assets/README.txt). The Razer logo in the repository is a single-colour version from the `simple-icons` package.

## Building from source (Linux)

```sh
sudo apt install mono-mcs mono-devel nsis
./build.sh      # produces dist/RazerSynapse.exe and Setup.exe
```

Sources: C# (WinForms, .NET Framework 4.x) in `src/`, installer script in `installer/Setup.nsi`.

## Known limitations

- The font is Arial; the original uses Razer's own typeface.
- The menu button (three lines) opens a menu with Settings, Check for updates (offline), About and Exit. The original's contents were not verified.
- No real login, cloud or updates.
