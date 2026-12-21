# Soccer N

A 2D football manager game for Windows. Offline career, or an online career with friends (2-8 players).

## Download and play

1. Open **[Releases](../../releases/latest)** and download `SoccerN-<version>.zip`.
2. Unzip it anywhere (for example on the Desktop).
3. Start **Soccer N.exe**. Nothing else has to be installed.

Windows may show "Windows protected your PC" because the game is not signed: press **More info**, then **Run anyway**.

## Online with friends

1. Everyone installs [ZeroTier](https://www.zerotier.com/download/) and joins the same network.
2. The host chooses **New Career → Online career → Host lobby**.
3. Friends type the host's ZeroTier IP and press **Join**.
4. Everyone picks a club (one club per player) and the host starts the game.

Everyone must use the **same version** of the game; the lobby refuses a different one.

## Updates

From version 2026.12.21-d61d236 on, the game updates itself: when a new version is out, the main menu shows
**Update now**. It downloads the new version, replaces the old game files and restarts. If you have an older
version, download the latest zip once.
Saves and settings are kept in `%APPDATA%\Godot\app_userdata\Soccer N`, so they stay.
