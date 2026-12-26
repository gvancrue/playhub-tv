# Arcade — your PC games on your LG TV, Apple TV style

> **Heads up:** this is a personal project, vibe coded for my own living room (an LG TV on webOS 4.5 + a Windows gaming PC). It works great for me. If it works for you too, enjoy! It's free, no support promised. **Arcade** was called **PlayHub** until v1.7.4. Same app: if you had PlayHub installed, it just updates and keeps everything. The PC side still uses the old name in its files (`PlayHub.ps1`, `PlayHub-PC.zip`).

**The idea:** turn on your TV, open Arcade, make sure your PC is on with **Sunshine** running, and start playing. No opening Moonlight, no typing IPs, no hunting for the game in a list.

![version](https://img.shields.io/badge/version-1.9.3-8b9bff) ![webOS](https://img.shields.io/badge/webOS-4.5%20(rooted)-555)

---

## What it does

**On the TV**
- An Apple TV–style home screen with your PC games: big backgrounds, logos, descriptions, release year and original console (SNES, N64, PS2…).
- **Pick a game → it starts on your PC and streams**, using Moonlight under the hood (Arcade reuses Moonlight's pairing).
- **Quit a game from the couch:** hold **SELECT + START** for 2 seconds. The game closes on the PC and you're back in Arcade.
- **Steam button** at the top: opens Steam in **Big Picture mode**.
- **PC off?** Arcade tells you, and can wake it up with Wake-on-LAN.
- **Controller-first:** navigate everything with a gamepad. **RT / LT** jump to the next / previous game. **Hold B** on the home screen to close Arcade completely. The TV remote works too (only arrows, OK and Back, so your color buttons stay yours).
- **Built-in Bluetooth panel** to pair and connect controllers. One controller is rock solid, two is fine. With three or more, the TV's Bluetooth may get flaky (Moonlight itself supports up to 4).
- Each game has its own page with **Play**, **Remove from Continue playing** and **Hide**.

**On the PC ("My library", a small page that opens in your browser)**
- Finds your **Steam, Epic and GOG** games automatically and keeps Sunshine in sync. No more adding apps by hand.
- **Add anything else:** any `.exe`, shortcut (`.lnk` / `.url`) or `.bat`, like emulators, recomps, ports, Xbox/Game Pass, EA, Ubisoft, Battle.net…
- **Choose which games show up on the TV** and drag them into the order you want.
- **Customize each game:** name, year, description (automatic from Steam or Wikipedia), cover, background and logo (from Steam, from **SteamGridDB** with a free key, or your own images), and console icon.
- **Hides the mouse pointer** while you play (automatic for controller games).
- **Fullscreen helper** for games that open in a window (borderless fullscreen, or it presses Alt+Enter / F11 for you).
- Runs hidden and starts with Windows. You only need to open the page when you want to change something.

## What you need

- An **LG TV with rooted webOS** and **[Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel)**. Built and tested on **webOS 4.5**; other versions may work, no promises.
- **[Moonlight TV](https://github.com/mariotaku/moonlight-tv)** from Homebrew Channel, **paired once** with your PC.
- A **Windows PC** with **[Sunshine](https://github.com/LizardByte/Sunshine)**, with a username and password set in its web page (`https://localhost:47990`).
- Optional: a free **[SteamGridDB](https://www.steamgriddb.com)** API key for lots more art.

## Install

### 1. On the TV
1. Open **Homebrew Channel** → **Settings** → **Add repository**.
2. Enter: `https://gvancrue.github.io/playhub-tv/apps.json`
3. Go back to the app list, find **Arcade** and install it. Updates arrive the same way.

The first time you open it, Arcade asks Homebrew Channel for root access for its background service (you'll just see the logo for a moment). Root is needed to read Moonlight's pairing, read controllers and use Bluetooth.

### 2. On the PC
1. Download **[PlayHub-PC.zip](https://gvancrue.github.io/playhub-tv/PlayHub-PC.zip)** and unzip it anywhere (it's 5 small files: a `.bat`, a PowerShell script and the web page).
2. Make sure Sunshine is running, then double-click **`Install.bat`**. Windows asks for administrator permission once, only so the TV can read your library over your home network. (Since it's a downloaded script, Windows SmartScreen may warn you: *More info → Run anyway*. It's all plain text, read it first if you like.)
3. **"My library"** opens in your browser with a 3-step setup: your Sunshine login, an optional SteamGridDB key, and which games you want on the TV.

That's it. From now on: **TV on → Arcade → play.**

To uninstall from the PC: `PlayHub.ps1 -Uninstall` (your games stay in Sunshine; `PlayHub.ps1 -RemoveGames` removes the ones it added).

## Recommendations

- **Use a cable** for the PC if you can, and 5 GHz Wi-Fi (or a cable) for the TV. It makes the biggest difference in streaming quality.
- In **Sunshine** → Configuration → Input, set **Emulated Gamepad Type** to **X360 (Xbox 360)**.
- **Steam's on-screen keyboard pops up in non-Steam games?** That's Steam's *Desktop Layout*. In Steam → Settings → Controller, turn off **Guide button focuses Steam** and **Guide Button Chords**, and in **Desktop Layout → Edit** remove the "Show keyboard" binding (or pick the *Gamepad* template).
- **Want to wake the PC from the TV?** Enable Wake-on-LAN in your BIOS and network adapter, and keep the PC on a cable.
- **Something's off?** On the TV go to **Controllers → Diagnostics**. It shows the whole picture, including the service log. A photo of that screen says almost everything.

## Old webOS Toolkit (beta) · v0.6.0

*Formerly "Bluetooth for Old webOS".* A separate, standalone app (it doesn't need Arcade) with the things old webOS TVs are missing: Bluetooth done right, your controller as a TV remote, a memory saver that keeps the TV from crashing, and diagnostics. Made on webOS 4.5. Install it from the same Homebrew Channel repository. Everything runs in one small background program, so it stays light on the TV's memory.

**The idea: you never have to open it.** Turn on the TV, turn on your controller, play. Your speaker or headphones connect by themselves. The app is only there to pair something new or change a setting.

**How to set it up**
1. Install it from Homebrew Channel and **open it once** (or open Arcade, which wakes it up too). From then on it starts by itself every time the TV turns on.
2. Pair your controller and your speaker/headphones in the app (**Add a device**). It shows step-by-step pairing tips for Xbox, PlayStation, 8BitDo, Switch Pro and audio devices.
3. That's it. Updates from Homebrew Channel apply by themselves too, no need to open the app again.

**Every day**
- **Controller:** turn it on (usually the Home / Guide button) and it reconnects to the TV. You'll see "*8BitDo Ultimate 2 Wireless connected*" over whatever you're watching, and it's ready for Moonlight, Arcade, RetroArch… Also works for controllers on USB or their own 2.4 GHz receiver, including **"PC mode" (XInput) receivers that old webOS can't read**, like the 8BitDo Ultimate 2C's: the Toolkit brings its own small driver for them, with vibration. Arcade and the Toolkit show how each controller is connected (Bluetooth, 2.4G receiver or USB).
- **Speaker / headphones:** your favorite ★ (the first one you connect becomes the favorite; you can change it) connects by itself right when the TV turns on and takes the TV sound **without webOS's "switch sound output?" prompt**. Speakers without ★ work as usual (webOS asks). If the favorite is off at that moment, it keeps trying for a few minutes. *(The no-prompt trick uses `com.webos.service.btaudiosrc`, found by the webosbrew community; if your TV doesn't have it, the app falls back to the standard way.)*
- **Notifications** when anything Bluetooth connects or disconnects.

**Your controller as a TV remote:** move around the TV menus, your launcher, Netflix, YouTube… with the D-pad or stick (A = OK, B = Back, Guide = Home; hold A for a long press, like YouTube's video menu). It steps aside by itself in Moonlight, Arcade and RetroArch, which read the controller directly. It learns your LG remote's exact buttons by itself: just use the app once with the LG remote. You can turn it off in Settings.
- **Use your own launcher** (like Hearth): in Settings → **Guide button opens**, pick any installed app, and the controller's Guide button opens it instead of LG's home screen. Optional: **Hold B to go home** (a quick press is still Back). If you also remap the LG remote's Home button with [LG Input Hook](https://github.com/Simon34545/lginputhook), both remotes take you to the same place.

**Also**
- **Replaces the old "Gamepads" app** ([webos-gamepad](https://github.com/Superd22/webos-gamepad)): it fixes controller permissions so Moonlight, RetroArch and other apps can read them, and cleans up stale controller entries at startup. You can uninstall Gamepads.
- If you also use Arcade, Arcade reads your controller through it from the very first second.
- **Free memory automatically:** old webOS TVs keep every video app you leave (Netflix, Prime Video, YouTube…) open in the background, and when memory runs out the TV can turn off or restart by itself. The app closes video apps you left behind after 10 minutes, or right away when memory runs low. It never touches the app in front, your launcher, LG home, HDMI inputs or music apps. You can turn it off in Settings.
- **Diagnostics** screen with its log and a "black box" (memory and power events, kept across restarts), for when something doesn't connect or the TV turns off by itself.
- Uninstalling it leaves nothing behind: the background program removes its own autostart and stops.

It's a first version: speaker auto-connect and sound switching depend on your TV model.

## Want to tweak it?

It's personal, but feel free to fork it and make it yours. The TV app is plain HTML/CSS/JS (Chromium 53–friendly) plus a small Node.js service (it has to run on the TV's very old Node), and the PC side is a single PowerShell 5.1 script plus a web page.

## Credits & thanks

Made by **Gabo** and **Claudio** 🎮

Standing on the shoulders of: [Moonlight TV](https://github.com/mariotaku/moonlight-tv) by mariotaku, [Sunshine](https://github.com/LizardByte/Sunshine) by LizardByte, [webOS Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) by the webosbrew team, [SteamGridDB](https://www.steamgriddb.com), Steam's store data and Wikipedia. The Bluetooth bits were inspired by [webos-gamepad](https://github.com/Superd22/webos-gamepad) by Superd22.

*Not affiliated with LG, Valve, Nintendo, Sony, Microsoft or any of the projects above. Rooting your TV is at your own risk.*
