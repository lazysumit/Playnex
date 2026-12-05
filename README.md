# PLAYNEX - EVERY GAME. ONE DESTINATION.
PLAYNEX is a personal game launcher for Windows. It finds the games you already have on your PC, puts them in one library with artwork, tracks your playtime and lets you launch everything from one place, with a mouse, a keyboard or a controller.

This repository holds the Rust / Tauri version: a single small program (about 10 MB) that starts fast and stays light on memory and processor use.

> Note: PLAYNEX is now fully built on Rust. Starting with the new releases, PLAYNEX has switched from the Electron version to Rust / Tauri. This repository holds the Rust / Tauri version: a single small program (about 10 MB) that starts fast and stays light on memory and processor use. The older Electron files and releases in this repository belong to the previous version (1.x) and are kept for reference only. For the current version, use the latest release.

![Home](https://github.com/lazysumit/Playnex/blob/b4c1252a06c35328f4e2fb1c563a3d573de32eff/NEON%20Theme.png)
![Home](https://github.com/lazysumit/Playnex/blob/0694d20ea3bf188d7a427d3dd3a291a319879bb6/Screenshot%202026-11-09%20234715.png)

Screenshots use demo data and placeholder artwork. Ratings shown in previews are sample numbers, not real scores.

# **Features**
## **Library**

* **Automatic game detection** for Steam, Epic Games, Xbox / Game Pass, Ubisoft Connect, EA app, Battle.net, GOG, Riot Games and Rockstar, plus any folder you scan and any custom `.exe` you add.
* **Artwork and details** (covers, banners, descriptions, genres, developer, publisher, release date). Steam artwork is used automatically; add a free SteamGridDB key for better art for non-Steam games.
* **Favourites and collections**, search, sort and filters, and a toggle to hide games you don't want to see.
* Non-game tools and launchers are filtered out of the library.
  
![Library](https://github.com/lazysumit/Playnex/blob/1fd7d4c3a737bcaf57345ffc6f1176c3498b9e77/library.png)

## ****Home and profile****

* Console-style Home with a big hero, a shelf of games and quick tabs: Continue, Favourites, Most played, Recently added, plus your own collections.
* Gaming profile with total playtime, sessions, streaks, charts, history, level and trophies.
* Playtime tracking that records each session while a game runs.
* Achievements: real Steam achievements (with your Steam Web API key and SteamID) and launcher trophies.

![Home Profile](https://github.com/lazysumit/Playnex/blob/9fe2c1a8948a707000ac6c45353dbb97acf00209/home.png)

## Controller, keyboard and built-in Controller Test page
* Full gamepad navigation (D-pad / stick, A select, B back, LB/RB switch tabs, X favourite) and a built-in controller test page.
* Keyboard: `1/2/3/4` Home / Library / Profile / Settings, arrows to move, `Enter` open, `Esc` back, `F` favourite, `/` search, `F10` fullscreen, `F11` screenshot.

![Controller Test](https://github.com/lazysumit/Playnex/blob/e7400a454d01ad02f3bc2a48c954d1291974b8cb/Controller%20Test%20page.png)

## **Ratings and reviews**
* Open a game's page for a Metacritic headline score and tiles for every platform (PC, PS5, Xbox and so on), with your platform highlighted.
* Critic and user reviews from Metacritic, Steam reviews, and RAWG, so you still get reviews without a Steam key.
* Ratings lookup: search any game by name, even ones you don't own.

![Ratings](https://github.com/lazysumit/Playnex/blob/1cd2effa1c600d825bda5d871cca6f971d8ea405/Live%20Launcher%20Game%20Rating.png)

## **Screensaver**
* Idle screensaver with a configurable clock, date, size and position.
* Library showcase of your own game banners, with an optional now-playing music card.
* Online wallpapers from Wallhaven, Bing daily photos, WallpaperCave and Wallhalla: 16:9 only, at 2K or 4K, in the topics you pick (gaming, nature, animals; optionally space, cars, cities). Switch between online pictures, game banners, or a mix.
* Fetched one picture at a time while the screensaver plays. Nothing is downloaded in bulk.
* Keep downloaded pictures toggle: off deletes them the moment the launcher closes; on keeps up to 20, 40 or 80 so the screensaver works offline. At the limit, each new picture replaces the oldest.
* Open folder and Delete pictures buttons to manage the files yourself.

![Screensaver settings](https://github.com/lazysumit/Playnex/blob/a5fcf4827b98157753d0e9b0fe053817de96a1c1/Live%20Launcher%20Screensaver%20Settings.png)

![Screensaver Live 1](https://github.com/lazysumit/Playnex/blob/4852de4d64288017e5d6fc9e8f67b992a0e4e587/Screensaver%20Live%201.png)
![Screensaver Live 2](https://github.com/lazysumit/Playnex/blob/52015c2276b5498e912a0944eb5b8da5eade1d85/Screensaver%20Live%202.png)

# **In-game overlay**
* Press `Ctrl+Shift+G` (changeable) for an overlay with CPU, RAM and GPU usage, over the game.
* Screenshot hotkey (`F10` by default), with a captures gallery.

![Overlay](https://github.com/lazysumit/Playnex/blob/e58448d2cf2c8d21f55c124d2f1b0d73392a1cb4/Overlay%20Live.png)

## Stores and prices
*Stores tab: search a game and compare prices across official stores and authorised key sellers, cheapest first, with the discount, the lowest price ever recorded, and Steam and Metacritic scores. Pick your region and currency (Steam shows its real local price; other stores are converted and marked as estimates). Links only open on a fixed list of official store sites.

![Store and Price](https://github.com/lazysumit/Playnex/blob/521fe0ad67c401c66b29a3020d88ea8f7bf86c01/Store%20and%20Price.png)
![Store and Price](https://github.com/lazysumit/Playnex/blob/521fe0ad67c401c66b29a3020d88ea8f7bf86c01/Store%20and%20Price%20Details.png)

## Interface styles and login
* Interface styles: the original PLAYNEX look (default, unchanged) plus complete alternatives for every screen: Neon Tokyo, Library Sidebar, Studio Light, Studio Dark and Aurora Glass. Settings, Appearance, Interface style.
* Display size: zoom everything from 50% to 200% (Settings, Appearance) or with `Ctrl +`, `Ctrl -` and `Ctrl 0`. Big screens (1080p, 1440p, 4K) are scaled automatically, and every screen of a style uses the same size.
* Choose your logo: Classic, Neon Outline, Studio Sunrise or Glow Dark (all game controllers), with an option to hide the name next to it. It also changes the window and tray icon.
* Login screen (optional, off by default): four switchable styles, Who's playing?, Lock screen, Key art sign in and a Controller where you press the glowing button for an animated unlock, with its own sounds. Optional 4 to 8 digit PIN (stored only as a salted hash on your PC), recovery key, auto-lock and `Ctrl+L`. This is a privacy screen, not file encryption.
* Interface sounds (optional, generated in the app) with eight sound packs: Launcher, Modern, Cyberpunk, Robotic, Games, Memes, Zen and Minimal.

![Interface](https://github.com/lazysumit/Playnex/blob/aed9d3a7bbfbc0fafb1e0f08d5e53a6fef4f1219/NEON%20Theme.png)
![Interface](https://github.com/lazysumit/Playnex/blob/aed9d3a7bbfbc0fafb1e0f08d5e53a6fef4f1219/Login%20Interface%202.png)
![Interface](https://github.com/lazysumit/Playnex/blob/aed9d3a7bbfbc0fafb1e0f08d5e53a6fef4f1219/Login%20Interface.png)

## Look and feel
* Dark, light or system theme, several colour themes, custom accent colour and background, glass effect.
* System tray, notifications, launch at startup, fullscreen "console" mode.
* Settings are organised into tabs: Appearance, Library, Screensaver, Launcher, Controls, Music, Integrations, Data (backup and export).

![Look and feel](https://github.com/lazysumit/Playnex/blob/aed9d3a7bbfbc0fafb1e0f08d5e53a6fef4f1219/Settings%20Appearance.png)
![Look and feel](https://github.com/lazysumit/Playnex/blob/aed9d3a7bbfbc0fafb1e0f08d5e53a6fef4f1219/Themes%20to%20choose.png)

## Artwork that changes by itself
With a SteamGridDB key, every game cycles through different covers, banners, logos (including animated GIF/WebP) and icons, every 30 minutes by default (10 minutes to 12 hours).
Settings, Integrations: on/off, Pause, interval, choose which types change, Change now, and Back to default artwork. A game's original artwork is never deleted, and you can pin one game's art. Your own custom art is never replaced.

![Artwork](https://github.com/lazysumit/Playnex/blob/fdff451ef40c302a1246ebe9f32dad2b2331de4b/Integrations%20Artwork.png)

## Phone remote (Android)
- Pair your phone once, then see which game is running, **take a screenshot**, **control music**, **quit the game**, and **shut down or restart the PC**, from anywhere on your network or VPN.
- Off by default. One-time pairing code, a secret token per phone, and paired phones can be removed at any time.
- **Shut down / Restart** are also on the PC under Settings, Remote, with a 10-second cancel window.
- Setup and security details: [docs/REMOTE.md](docs/REMOTE.md).

![Remote Access](https://github.com/lazysumit/Playnex/blob/cbae428b6764c4cbe5bfabe9ce95cc1ccdcc7622/phone-remote.png) ![Remote Settings](https://github.com/lazysumit/Playnex/blob/cbae428b6764c4cbe5bfabe9ce95cc1ccdcc7622/remote-settings.png)

## Music
* Detects running music apps (Spotify and others) and shows now playing in the top bar and on the screensaver, with play / pause / skip controls.

![Music](https://github.com/lazysumit/Playnex/blob/bad3f061798d1e78adaa8df09e35b85923a00713/Music%20Live.png)

## Auto Update / Check for updates
* PLAYNEX looks for a newer release shortly after it starts and then every few hours. When one is found it shows the version and the short release notes with Download, Later and Skip this version. After the download it asks once more before it closes and opens the installer. It never installs on its own. You can turn the check off, or run it by hand, in Settings > Data > Updates.
* Only files published in this repository's releases are accepted, and the download is checked against its checksum.

![Update](https://github.com/lazysumit/Playnex/blob/b4c1252a06c35328f4e2fb1c563a3d573de32eff/Check%20Updates.png)
![Update](https://github.com/lazysumit/Playnex/blob/a992d3cbcd87f604c819fd1950bcff5531d6431f/New%20Update.png)

## Build from source
* Install Rust from https://rustup.rs (default options).
* Unzip the source from the release and double-click `build-windows.bat`.
* The finished app is in the `release` folder. The script can also build the installer and delete the large build folder afterwards.
If the Rust compiler crashes with `0xc0000005`, run `rustup update stable`, move the folder to a short path such as `C:\playnex-tauri` and pause your antivirus while building.

## Download
Grab the installer from the Releases page: `Game-Launcher-Setup-<version>.exe`. Windows 10 or 11, 64-bit.

# Build it yourself
* You need Node.js 18 or newer on Windows.
```bash
git clone https://github.com/<your-user>/<your-repo>.git
cd <your-repo>
npm install
npm start          # run the app
npm test           # unit tests + privacy check
npm run dist       # build the installer into dist/
```
* On Windows you can also double-click `build-windows.bat`: it checks the project, installs, builds, and checks the finished installer.
* No Windows PC? Run the Build Windows installer workflow on the Actions tab, or push a tag starting with `v` (for example `v1.6.4`), and download the installer from the run's artifacts.

## Optional keys (Settings, Integrations)
* Key	What it does
* SteamGridDB	Better artwork for non-Steam games
* Steam Web API key + SteamID	Real Steam achievements
* RAWG	Extra ratings and metadata
* Keys are stored only in your local settings file. They are never part of the code or the installer.

## Privacy
* No telemetry, no account, no analytics. The app only contacts the sites needed for artwork, ratings and wallpapers, and only when you use those features.
* The installer is built so it carries no details of the computer it was built on. `tools/privacy-check.js` scans the project before the build and the finished installer after it, looking for the builder's user name, computer name, home folder, user-profile paths, e-mail addresses, private IPs and MAC addresses. If anything is found the build stops and the installer is deleted. Run it any time with `npm run check:privacy`.
* Downloaded wallpapers live in the system temp folder and are deleted when the launcher closes, unless you turn on Keep downloaded pictures (then they sit in the app's data folder until you delete them).

## Your data and privacy
* Your library, settings and playtime stay on your PC in PLAYNEX's own data folder. Nothing is uploaded.
* PLAYNEX contacts the internet only for the features you use: artwork and ratings lookups, store prices, web wallpapers, the update check and, if you turn it on, the phone remote on your own network.
* Optional API keys (for example for artwork) are stored only on your PC.

## Project layout
```
main/        Electron main process: scanners, tracker, store, ratings, wallpapers, music, overlay
  scanners/  One detector per store (Steam, Epic, Xbox, Ubisoft, EA, Battle.net, GOG, Riot, Rockstar)
renderer/    The interface: views, styles, showcase (screensaver), overlay
tests/       Unit tests, plus UI preview scripts (need Playwright)
tools/       privacy-check.js
build/       App icons
.github/     Windows installer workflow
```
## Tests
`npm test` runs the parser, launch, ratings and wallpaper tests and the privacy check. UI previews (optional, need Playwright): `node tests/ui/screenshots.js ./shots`.

## Notes and disclaimers
* Game Launcher is an independent personal project. It is not affiliated with or endorsed by Sony, Microsoft, Valve, Epic Games, Metacritic, RAWG, or any store or wallpaper site mentioned here. All names and trademarks belong to their owners.
* Ratings, reviews, artwork and wallpapers come from third-party sites and stay the property of their owners. Wallpapers are fetched for personal viewing and are not redistributed by this project.
* Some sources have no official API and are read from their public pages, so they can change or stop working without notice. The app shows a clear message when a source can't be reached.
* The look is inspired by console dashboards; it contains no code or assets from any console.

## License
* MIT
