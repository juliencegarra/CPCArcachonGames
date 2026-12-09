# Arcachon Games

**A six-event sports game for the Amstrad CPC 6128 - on one disk, in French and English.**

Skate, foot bag, surf, roller skating, BMX and flying disc, plus a hidden tile game, a menu with records, judges and trophies, and AY music. It also runs from a cartridge on the CPC 6128 Plus.

![Title screen](docs/clips/titre.gif)

## Why this game?

The Amstrad CPC version of *California Games* was not a great port - and there was better to do, in an even more paradisiacal place: the Arcachon basin. So here are six events, sun, sea, sand and stilt huts, made for the CPC.

## The events

| | |
|:---:|:---:|
| ![Skate](docs/clips/skate.gif)<br>**Skate** - pumping, aerials, hand plant | ![BMX](docs/clips/bmx.gif)<br>**BMX** - jumps over the rocks, tricks |
| ![Surf](docs/clips/surf.gif)<br>**Surf** - air off the lip of the wave | ![Surf judges](docs/clips/surf_juges.gif)<br>**Surf** - the judges' scores |
| ![Roller](docs/clips/roller.gif)<br>**Roller skating** - obstacles, tricks | ![Flying disc](docs/clips/disque.gif)<br>**Flying disc** - throw, diving catch |
| ![Foot bag](docs/clips/footbag.gif)<br>**Foot bag** - kicks, header, spin | ![Tile game](docs/clips/tuiles.gif)<br>**Hidden tile game** - unlocked by a record |

*Footage of the real game, captured from the disk image in an emulator and played by a bot.*

## Menus and screens

| | |
|:---:|:---:|
| <img src="docs/screens/principal_en.png" width="400"><br>Main menu | <img src="docs/screens/commandes_en.png" width="400"><br>Controls |
| <img src="docs/screens/choix_bmx_en.png" width="400"><br>Event choice | <img src="docs/screens/trophees_en.png" width="400"><br>Trophies |
| <img src="docs/screens/disquette_en.png" width="400"><br>Saving the records to disk | <img src="docs/screens/records_en.png" width="400"><br>Records |

## Play it

Download an image from [`roms/`](roms):

| File | For |
|---|---|
| `arcachon_en.dsk` / `arcachon_fr.dsk` | CPC 6128 (disk), English / French |
| `arcachon_en.cpr` / `arcachon_fr.cpr` | CPC 6128 Plus (cartridge, 128 KB needed), English / French |

On a CPC 6128 or in an emulator, insert the disk and type:

```
RUN"ARCACHON"
```

The `.cpr` cartridge starts by itself on a 6128 Plus (not the 464 Plus or GX4000).

## Controls

Joystick, or keyboard: cursor keys and Space (Fire). Esc leaves the current event.

| Event | Controls |
|---|---|
| Skate | Down going down, Up going up: pump. At the lip, towards the inside: kick turn / half turn. Fire held in the air at mid-height: hand plant |
| BMX | Right: pedal. Fire: jump. Up/Down: change lane. Left: wheelie. In the air: Up table top, Down 360, Left back flip, Right front flip |
| Surf | Fire: start. Left/Right: turn the board (hold Fire to turn twice as fast) |
| Roller | Up and Down in turn: push. Fire held: crouch, released: jump. Up-Left / Down-Left: tricks |
| Foot bag | Fire: kick. Left/Right: walk. Up: head. Down: spin, then Fire for the special kicks |
| Flying disc | Left: start the gauge; Right: speed; Left again: angle. In flight: Left/Right run, Fire dive |

## Under the hood

- Split screen mode 0 / mode 1 on the Gate Array interrupts: 16-colour scenery, mode 1 score panel.
- Hardware CRTC scrolling (R12/R13) for the flying-disc panorama and the roller beach.
- Double buffering, sprites in the 6128's extra banks, sprites compiled at start-up.
- A 1 KB resident loader that drives the floppy controller directly and decompresses ZX0 in place - while keeping the "EVENT k / 6" screen alive.
- Six events, a menu with 26 screens and a tile game in 402 sectors of one disk.
- Shared AY sound engine: 3-voice music and effects.

## Made with Claude

Coded with the assistance of Claude 5.5.

## Source code

Coming soon - the source code will be published shortly. Only the playable images for now.

## Français

La version CPC de *California Games* n'était pas un grand portage, et il y avait mieux à faire, dans un endroit encore plus paradisiaque : le bassin d'Arcachon.

**Arcachon Games** est un jeu de six épreuves sportives pour Amstrad CPC 6128 : skate, foot bag, surf, roller, BMX et disque volant, avec un jeu de tuiles caché, un menu complet (records, juges, trophées) et de la musique AY. Il tient sur une seule disquette, en français et en anglais, et existe aussi en cartouche pour CPC 6128 Plus.

Téléchargez l'image voulue dans [`roms/`](roms) (`arcachon_fr.dsk` pour la disquette, `arcachon_fr.cpr` pour la cartouche Plus), puis tapez `RUN"ARCACHON"` sur le CPC ou dans un émulateur. Le code source sera publié bientôt. Codé avec l'assistance de Claude 5.5.

## Licence

Copyright (C) 2026 Julien Cegarra - GNU General Public License v3 or later (see [`LICENSE`](LICENSE)). The game includes the ZX0 decompressor (c) 2021 Einar Saukas, BSD 3-Clause. No file from any original game is included.