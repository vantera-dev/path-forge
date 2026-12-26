<p align="center">
  <img src="imagens/capa.png" alt="Path Forge, Build Companion for Path of Exile 2" width="900">
</p>

<p align="center">
  <b>The next point in your build, right on top of the game.</b><br>
  Paste a guide link and Path Forge shows what to allocate now, one point at a time.
</p>

<p align="center">
  <a href="https://github.com/vantera-dev/path-forge/releases/latest/download/Path-Forge-Instalador.exe"><img src="imagens/download.png" alt="Download for Windows" width="240"></a>
</p>

<p align="center"><a href="README.md">Português</a> | <b>English</b></p>

> The app interface is currently in Brazilian Portuguese only.

---

<p align="center">
  <img src="imagens/ponto.png" alt="Path Forge window with the passive tree, the guide stages and the next point" width="900">
</p>

## What it does

- **Reads the guide for you.** Works with Mobalytics and Maxroll links, `.build` files and Path of Building codes.
- **Puts everything in order.** Passives, ascendancy, gems and items are grouped by stage, from campaign to endgame.
- **Follows your game.** When you allocate a point in game, it moves on to the next one.
- **Tells you what to refund.** When a stage changes, it lists the points to remove first, then the ones to add.
- **Highlights points in the Build Planner.** The next points also show up inside the in-game tree.

### On top of the game

<p align="center">
  <img src="imagens/overlay.png" alt="Path Forge overlay with the next point and the queue" width="348">
</p>

A small panel shows the current point, where it sits on the tree and what comes next.

### How far you are from the final build

<p align="center">
  <img src="imagens/progresso.png" alt="Progress tab with the guide stages and milestones" width="900">
</p>

The Progress tab brings together the stages, the notables you still need and what to do next.

## Install

1. Download [Path-Forge-Instalador.exe](https://github.com/vantera-dev/path-forge/releases/latest/download/Path-Forge-Instalador.exe) and run it.
2. If Windows shows a warning, click **More info**, then **Run anyway**. It appears because the installer isn't digitally signed yet.
3. Paste your guide link at the top of the window and click **Seguir guia** (Follow guide).
4. Already partway through? Open the stage you're on and click **Já tenho tudo até aqui** (I have everything up to here).
5. In game, use **Windowed Fullscreen** (Options › Graphics › Display Mode).

To see the points highlighted in the in-game tree, press **P**, open the Build Planner and pick **Path Forge - próximos pontos**.

## Updates

Path Forge checks for a new version when it opens and every 4 hours. When there is one, a button appears at the top of the window. It only downloads and installs if you confirm, and your guides stay saved. Changes are listed in the **Hotfix** tab and on the [releases page](https://github.com/vantera-dev/path-forge/releases).

## Shortcuts

| Shortcut | What it does |
|---|---|
| `Ctrl` + `Alt` + `T` | Shows or hides the overlay |
| `Ctrl` + `Alt` + `J` | Marks the current point as done |
| `Ctrl` + `Alt` + `K` | Undoes the last mark |

## What it accesses

**In the game, only two things:**
- `Client.txt`, the log the game itself writes;
- the `BuildPlanner` folder, made for third-party guides.

**Online:** the guide page you paste, and GitHub to check for new versions.

**What it doesn't do:** it doesn't read the screen or the game's memory, press keys, click for you, or ask for an account or password.

Grinding Gear Games doesn't approve third-party programs. Using Path Forge is your decision.

## Questions

**The overlay doesn't show up.**
Check that a guide is open, the game is in Windowed Fullscreen and **Mostrar em cima do jogo** (Show on top of the game) is on in the settings.

**I allocated a point and it didn't move on.**
Check the bottom bar to see whether the game log was found. If not, click **Escolher** (Choose) and select `Client.txt` in the game's `logs` folder.

**I closed the window but it's still running.**
It stays in the Windows system tray. To quit, right-click the icon and choose **Sair** (Quit).

**I found a bug or have an idea.**
Open an [issue](https://github.com/vantera-dev/path-forge/issues), ideally with the guide link and a screenshot.

## Credits

Tree, icons and class portraits: [poe2-skilltree-export](https://github.com/grindinggear/poe2-skilltree-export) by Grinding Gear Games. Gem data: [Path of Building PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) (MIT). Inter typeface (SIL OFL 1.1). Built with Electron, electron-updater and qrcode-generator (MIT). The idea of an overlay that follows `Client.txt` came from [Olho de Gato](https://github.com/lbfpalmieri/olho-de-gato) by Buzi.

<sub>This product isn't affiliated with or endorsed by Grinding Gear Games in any way.</sub>

<p align="center"><sub>Designed & Developed by <b>VANTERA</b></sub></p>
