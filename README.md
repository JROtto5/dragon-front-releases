# Dragon Front: desktop beta builds

Downloads for **Dragon Front**, a fast near-future shooter (bots, campaign, Dynasty Defense).

[![Dragon Front in a Team Deathmatch match on Forbidden Court: first-person rifle view down a red palace corridor, a friendly teammate ahead, minimap, score and timer, Dragon Rush meter and ammo counter](screenshots/in-match.png)](https://dragon-front-delta-one.vercel.app/)

<sub>A Team Deathmatch vs bots on Forbidden Court, captured from the v0.3.0 browser build.</sub>

- **Play in the browser:** https://dragon-front-delta-one.vercel.app/
- **Downloads page (with checksums):** https://dragon-front-delta-one.vercel.app/downloads/

This repository holds **only the release binaries, this README and screenshots**. The game's source code is not here.

## Screenshots
[![Dragon Front main menu: quick play, campaign, objective, small squad and co-op modes, daily goals and the operator](screenshots/main-menu.png)](https://dragon-front-delta-one.vercel.app/)

<sub>The v0.3.0 main menu.</sub>

## Builds
See [Releases](../../releases). Each release lists a SHA-256 for every file in `SHA256SUMS.txt`.

| File | Platform |
|---|---|
| `DragonFront-<version>-x86_64.AppImage` | Linux x64. Run `chmod +x` on it, then start it. |
| `DragonFront-Setup-<version>.exe` | Windows 10/11 x64 installer |

**These are unsigned beta builds.** Windows SmartScreen will say the publisher is unknown: choose *More info*, then *Run anyway*. Check the SHA-256 before you run a file:
- Linux: `sha256sum <file>`
- Windows PowerShell: `Get-FileHash <file> -Algorithm SHA256`

Online multiplayer is not available yet ("coming soon"). Vs-bots, the campaign and the offline modes work.

Credits and third-party licences: https://dragon-front-delta-one.vercel.app/credits/
