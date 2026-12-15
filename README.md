# Americas Launcher

**The one-click launcher for GTA 6 on Windows.** It sets up, updates and starts the compatibility layer for you — no compiling, no hunting for the right zip, no command line.

<p align="center">
  <a href="https://bit.ly/americaslauncher">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_FOR_WINDOWS-2ea043?style=for-the-badge&labelColor=0d1117&logo=windows&logoColor=white" alt="Download for Windows" height="56">
  </a>
</p>

133 MB · Windows 10/11, 64-bit · v2.6.2

---

## What it does

- Installs, updates and starts runners in one click — pick one, press Install, press Launch
- Handles the boring half: winget pulls Git, the C++ build tools and Rust, then builds the runner on your PC
- Home screen with Quick Play: check for update, build, play, all in one place
- Live port status from Portwatch VI, so you see which runner is furthest along
- Mods Installer: trainers, custom radio, DLSS and frame-gen unlocks
- Ten-slot save backup, and one-click opening of every save and mods folder
- Resolution and graphics settings editable from the launcher, saved as you change them
- Adds itself to Steam as a shortcut, so Steam Input and the overlay work
- Up to three custom runners from any repository, if you want to try something else

No account. No key check. Free and open source.

---

## Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Graphics** | DirectX 12 GPU with Shader Model 6.6 and mesh shaders |
| **Storage** | A few GB for the build tools, plus room for the game |
| **Internet** | Needed for the first setup and updates |
| **Game** | Your own copy, unpacked on your PC |

---

## Install

1. **Download** with the button above and extract it into a folder you keep.
2. **Run `AmericasLauncher.exe`.** It is self-contained — no .NET install, no dependencies to fetch by hand.
3. **Settings → Game.** Point **Game Folder** at the folder with your unpacked game files, and **Game Executable** at the executable inside it.
4. **Launch tab.** Pick a runner and press **Install**. The launcher fetches and builds it; first time takes several minutes and the log shows every step.
5. **Press Launch.** In game, **F1** opens the game's own settings menu.

If a runner gives a black screen or a crash, switch between Xbox Series X and S in Runner Settings, or try a different runner.

### Windows warned me

SmartScreen shows "Windows protected your PC" on any new unsigned `AmericasLauncher.exe`. Click **More info**, then **Run anyway**.

Download only from the button above. Fake repositories and copycat domains carrying this name are common.

---

## Saves and mods

Saves live in the runner's own folder under `LocalAppData`. Use the ten-slot backup before an update — it is one click and it has saved people.

Mods install from the launcher's Mods Installer. Delete runs the mod's own uninstaller and keeps your music and settings.

---

## Update

The launcher checks for a new version when it starts. Turn on Auto Update and it installs itself; otherwise press Update Now in Settings.

---

## FAQ

**Does it include the game?**
No — the launcher ships no game files. You point it at your own unpacked copy once, and it handles everything else from there.

**Which runner should I pick?**
Start with the one furthest along on the Port Status tab. Each card says which graphics card it prefers. If one fails, try another — they behave differently.

**Is it free?**
Yes. Free and open source, no paywall, no survey, no sign-up, no password.

**Which graphics card does it work on?**
A DirectX 12 card with Shader Model 6.6 and mesh shaders. Cards without them will not start the runner at all.

**Does it work on Mac or Linux?**
Windows 10 and 11. A Linux companion exists; macOS is not supported.

**Can I keep more than one runner installed?**
Yes. Each has its own folder under `LocalAppData`, and they do not collide.

---

## Legal

Unofficial tool. Not affiliated with, authorized or endorsed by Rockstar Games or Take-Two Interactive. "Grand Theft Auto", "GTA" and "Vice City" are trademarks of their respective owners. Game assets © Rockstar Games / Take-Two Interactive.

Use with game files you legally own.
