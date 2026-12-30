<div align="center">

<img src="docs/icon.png" width="128" alt="A chicken with a gaming headset">

# CS2tracker

Your Premier and Competitive matches, with stats and the mistakes worth fixing. They show up by themselves.

<a href="https://github.com/Matei2193/CS2-Traker_ExE/releases/latest/download/CS2Traker-Setup.exe"><img src="docs/download.png" width="380" alt="Download for Windows"></a>
<a href="https://matei2193.github.io/CS2-Tracker_ExE/"><img src="docs/lite.png" width="380" alt="Open Lite in your browser"></a>

Free. The program is for Windows. **Lite** opens in any browser on a computer, also on a Mac: [what it does](#cs2tracker-lite).

</div>

## How to install

<a href="https://github.com/Matei2193/CS2-Traker_ExE/releases/latest/download/CS2Traker-Setup.exe"><img src="docs/steps.png" alt="1. Download and open the file. 2. If a blue window appears, click More info, then Run anyway. 3. Click Install, then Finish."></a>

1. Click the big **Download** button above. Open the file **CS2Traker-Setup.exe** from your Downloads folder.
2. If a blue window says "Windows protected your PC", click **More info**, then **Run anyway**. Windows shows it because the
   program is not signed. If the browser holds the file back, choose **Keep**.
3. Click **Install**, then **Finish**.

## How to use it

1. Start **Steam** and sign in. Close CS2.
2. Open **CS2tracker**. Your matches appear in its window after a minute or two.
3. That's it. Leave it running and play. New matches appear after you close CS2.

When you close the window, the program stays next to the clock, as a small chicken. Right-click it to check for matches, start it with Windows, or quit.
When a new version is out, it asks if you want to update. The box in the bottom left corner also shows it: click **Update now** there,
or untick **Check automatically** if you do not want it to look by itself. **What's new** lists what changed in each version.
Under **Settings** you choose the theme, the text size, what opens first and how the program starts, and bring back deleted matches.

The **Aim trainer** page has one-minute exercises for flicks, headshots and tracking. **Your duels** lets you fight again up to ten gunfights you lost in your matches. Type in your CS2 sensitivity first, so the mouse turns as in the game. Paste your CS2 crosshair code to play with your own crosshair.

![A match in CS2tracker](docs/app.png)

## CS2tracker Lite

The same match pages in your browser, with nothing to install. The program does more: it brings in your matches by itself.

1. Get the recording of a match, called a demo. In CS2, open your matches and download one; the file is in the CS2 folder,
   under `game/csgo/replays`. On FACEIT, open the match and click **Watch demo**.
2. Open [CS2tracker Lite](https://matei2193.github.io/CS2-Tracker_ExE/), click **Load demo** and choose the file.
3. Keep the page open while it reads. A large demo can take a few minutes.

The demo is read inside your browser and is not uploaded. Your matches stay in that browser, on that computer. Lite has no
Highlights and does not find new matches.

<details>
<summary><b>Something is not working</b></summary>

- **No matches?** Read the line at the top of the page. It says what is wrong, for example that Steam is not running.
- **Clips of your good rounds?** They are off until you want them. Under Highlights, tick **Record my good rounds**, then click **Start recording** before a match and pick your screen with sound. Rounds with 3 or more kills are kept on your computer, up to 1 GB; then the oldest are deleted. It can cost a few FPS. The first time, restart CS2 afterwards.
- **Only a few matches?** Steam gives the last 8. For older ones, click **Get older matches** under Dashboard and sign in on
  Steam's own page. The newest 30 get the full analysis if their recording still exists (about a month). The rest show the
  score and scoreboard.
- **FACEIT matches?** Open the match on FACEIT and click **Watch demo**. The program finds the file in your Downloads folder
  and adds the match.
- **Several accounts?** Sign in to each one in Steam while the program runs. Each becomes a profile.
- **Remove it:** Windows Settings, Apps, CS2tracker, Uninstall.

</details>

## Is it safe?

It does not see your Steam password. It does not touch the game, and asks Steam nothing while CS2 is running. It gets the match list from your running Steam the same way
[CS Demo Manager](https://cs-demo-manager.com) does. Recordings are read on your computer and nothing is uploaded. Valve gives no
official guarantee for programs like this.

## Credits

- [boiler-writter](https://github.com/akiver/boiler-writter) by AkiVer, a separate program that comes with the installer and
  gets the match list from Steam. Its licence is GPL-3.0, and its source code is at that link.
- [demoinfocs-golang](https://github.com/markus-wa/demoinfocs-golang) reads the recordings (MIT licence).
- [cs2-crosshair](https://www.npmjs.com/package/@setposgg/cs2-crosshair) reads crosshair codes (MIT licence).

The map images and logos come from Counter-Strike 2 and belong to Valve Corporation. They are used non-commercially. This
project is not affiliated with Valve.
