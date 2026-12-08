# ArcadELEC

An arcade for Amlogic boxes with CoreELEC: walk among the cabinets on the girders, stand in front
of one and play.

**Website:** https://demoniodeb.github.io/ArcadELEC/ · [Español](README.es.md) · [Português](README.pt.md)

> **The first downloadable version is being prepared.** These instructions explain how it will
> be used.

## What you need

- An Amlogic TV box that works with CoreELEC.
- A microSD card, 16 GB or larger.
- A USB controller: gamepad or arcade panel.
- Your games (the arcade comes with no games).

## 1. Download

Go to [**Releases**](https://github.com/demonioDeb/ArcadELEC/releases) and download the image for your box.

## 2. Flash it to the card

1. Install [balenaEtcher](https://etcher.balena.io) on your PC.
2. Choose the image you downloaded, choose the card and press **Flash**.

## 3. Turn on the box

1. With the box off, insert the card and turn it on.
2. The first start takes a few minutes. When it's done, the arcade appears.

If your box starts in Android, check [coreelec.org](https://coreelec.org) for how to start
CoreELEC from the card.

## 4. Set up your controller

Xbox and PlayStation controllers work on their own. For any other one:

1. Press **START** to open the menu.
2. Go to **AJUSTES › CONTROLES › CONFIGURAR CONTROL** (Settings › Controls › Set up controller).
3. Press each button the screen asks for.

The same setup works for the arcade and for the games.

## 5. Add your games

Copy your **.zip** files (FinalBurn Neo set) into their system's folder inside `roms`, for example
`roms/cps2/` or `roms/neogeo/`. Then, in the menu: **APAGAR Y REINICIAR › REINICIAR EL ARCADE**
(Power › Restart the arcade), and they show up as cabinets.

> Copying games from the PC over the network or from a USB stick comes with the first version.

Only use games you have the right to use.

## How to play

| | |
|---|---|
| **Stick** | Walk and climb ladders |
| **Up** in front of a cabinet | Open its sign |
| **Button 1** | Enter the system / play |
| **Button 2** | Close the sign or the list |
| **Button 3** | Game list (from a sign) |
| **Button 4** | Show the names (in the list: favorite) |
| **START** | Menu |
| **The door** | Back to the main hall |

**Inside a game:** COIN adds credits and START begins. To leave the game, hold **START + COIN**
for one second.

The arcade's menus are in Spanish for now; English is on the way.

## Credits

- **DKAFE**, by Jon Wilson (10yard): the frontend it is based on. https://github.com/10yard/dkafe
- **FinalBurn Neo**, by the FBNeo team: the emulator (personal, non-commercial use). https://github.com/finalburnneo/FBNeo
- **CoreELEC**: the box's system. https://coreelec.org
- **Arcade-History**: every game's history. https://www.arcade-history.com
- **pygame** and **SDL**. https://www.pygame.org · https://www.libsdl.org
- **Press Start 2P** (CodeMan38) and **tom-thumb** (Robey Pointer): the fonts.

ArcadELEC is not affiliated with any of these projects. Progress: [CHANGELOG.md](CHANGELOG.md)
