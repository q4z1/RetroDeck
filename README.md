# RetroDeck

A launcher for **Plus/4**, **C64**, **Amiga** and **MEGA65** games, and for
native Linux games (**PC**), made for the Steam Deck: pick a game with the controller, it starts fullscreen in its
emulator, and **View** asks whether to end it and go back. It runs in Steam's Game
Mode and on the desktop, on the Deck's own screen (1280×800) and on an
external one (1920×1080); the layout scales to whatever screen it gets.

All emulators are built from source into [toolchain/](toolchain/setup.sh);
nothing is installed on the system.

![RetroDeck on an external screen, 1920×1080: the MEGA65 games, Space Commander's title](screenshots/mega65-1080p.png)

| | |
| --- | --- |
| ![RetroDeck on the Steam Deck, 1280×800: the Plus/4 games](screenshots/plus4-deck.png) | On the Deck's own screen (1280×800) the same layout, scaled. The title screenshots come from the games themselves ([Title screenshots](#title-screenshots)); the shoulder buttons change the system. |

| System | Emulator | From |
| --- | --- | --- |
| Plus/4 | VICE 3.10 `xplus4` (or YapeSDL or plus4emu, X in the list switches) | `toolchain/vice/`, `toolchain/bin/yapesdl`, `toolchain/bin/plus4emu` |
| C64 | VICE 3.10 `x64sc` | `toolchain/vice/` |
| Amiga | `retrodeck-amiga`: RetroDeck's own front end on the vAmiga core, A500 with your Kickstart 1.3 | `build/bin/`, core in `toolchain/src/vAmiga`, Kickstart in the Amiga games folder |
| MEGA65 | Xemu `xmega65` (our fork) with the MEGA65 ROM 920413 | `toolchain/bin/xmega65` |
| PC | none: the game's own Linux program (see [PC games](#pc-games)) | the games folder |

## Building

```sh
./build.sh
```

does everything on the host, also when started from VS Code's Flatpak
terminal: `toolchain/setup.sh` builds what is missing, then CMake builds the
launcher and the Amiga front end into `build/bin/`. The first run takes a
while (VICE, the vAmiga core, the 268 MB for the MEGA65 ROM); after that
only what changed is rebuilt.

In VS Code, Ctrl+Shift+B runs it (`.vscode/tasks.json`). CMake Tools is
kept from configuring on its own (`.vscode/settings.json`): inside VS Code's
Flatpak it would write the sandbox's compiler and library paths into
`build/`, and `./build.sh` would then fail.

`toolchain/setup.sh` first checks the build tools the system needs (gcc,
cmake, make, pkg-config, git, curl, flex, bison, python, bsdtar, SDL2,
zlib, for plus4emu PortAudio, libsndfile, SDL 1.2 (sdl12-compat) and
GLU, and for gpu-screen-recorder Meson, Ninja, FFmpeg, libva, PipeWire,
libpulse, libdrm, Wayland, D-Bus, libcap and a few X11 libraries) and, if some are missing, names them with the `pacman` line that
installs them; it installs nothing itself. Then it takes everything from
the net, at pinned versions:

| Piece | Source |
| --- | --- |
| VICE 3.10 | release tarball from SourceForge, SDL2 user interface, installed into `toolchain/vice/`, with `toolchain/patches/vice-drive-warp.patch` (`-drivewarp`: warp while a drive motor runs) |
| xa 2.4.1, dos2unix | only for building VICE; xa from floodgap.com, dos2unix a stand-in script; both stay in `toolchain/src/shims/` |
| YapeSDL | [q4z1/yapesdl](https://github.com/q4z1/yapesdl), branch `feature/start-fullscreen` (`YAPE_FULLSCREEN=1` opens it fullscreen), with `toolchain/patches/yapesdl-gamepad.patch` (all SDL events each frame, so the stick does not lag; `YAPE_PADKEYS=off`: the gamepad's buttons only fire; from the branch `fix/sdl-gamepad-event-queue`) , `toolchain/patches/yapesdl-load-turbo.patch` (`YAPE_LOAD_TURBO=1`: warp while a drive works) and `toolchain/patches/yapesdl-retrodeck-screenshot.patch` (the screenshot, see [Controls](#controls); written as a PNG with RetroDeck's `third_party/stb/stb_image_write.h`, which `setup.sh` copies into its tree) |
| plus4emu | [istvan-v/plus4emu](https://github.com/istvan-v/plus4emu) at its last commit (2020), with `toolchain/patches/plus4emu-*.patch`: `scons4` (its SConstruct with SCons 4), `home` (`PLUS4EMU_HOME`: a folder of its own instead of `~/.plus4emu`, and no `p4makecfg` window on the first start), `fullscreen` (`PLUS4EMU_FULLSCREEN`: full screen without the menu bar), `load-turbo` (`PLUS4EMU_LOAD_TURBO`: no speed limit while a drive's LED is lit), `default-audio` (`PLUS4EMU_DEFAULT_AUDIO`: PortAudio's default output, through PipeWire – the first device, which plus4emu took, is a raw `hw:` one the sound server holds, and stayed silent), `retrodeck-f12` and `retrodeck-screenshot` (F12 to RetroDeck, the screenshot, see [Controls](#controls)); built without Lua (it wants 5.1 to 5.3, only for its debugger's scripts); its ROMs and keyboard map go to `toolchain/rom/plus4emu/` |
| FLTK 1.3.9, SCons 4.8.1 | only for building plus4emu, in `toolchain/src/` (the system's FLTK is 1.4): from fltk.org and SourceForge |
| Xemu | [q4z1/xemu](https://github.com/q4z1/xemu), branch `audio-sync`, with the changes in `toolchain/patches/` applied to the clone: its window opens centered (see [Screens](#screens)), `-hdosvirt`'s readfile maps the SD-card buffer at `$DE00` as Hyppo does (see [MEGA65 games with data files](#mega65-games-with-data-files)), a character's transparent pixel (after a GOTOX with bit 7) leaves the foreground below it, so sprites behind the background stay hidden there (`xemu-rrb-transparent-fg`: Zak McKracken's actors stood in black boxes), and only the pad RetroDeck chose plays, its left stick and D-pad together, A and B fire (`xemu-retrodeck-gamepad`: Xemu took every event of every joystick as its one joystick, so a stick's wobble near the middle, or another controller, ended the direction the D-pad still held) |
| vAmiga core | [dirkwhoffmann/vAmiga](https://github.com/dirkwhoffmann/vAmiga), the same commit as `amiga-run` in [q4z1/MEGA65](https://github.com/q4z1/MEGA65) |
| gpu-screen-recorder 6.1.5 | [repo.dec05eba.com/gpu-screen-recorder](https://repo.dec05eba.com/gpu-screen-recorder), for [recording a game](#recording-a-game); `gpu-screen-recorder` and `gsr-kms-server` into `toolchain/bin/`, without its systemd service and NVIDIA modprobe file |
| `MEGA65.ROM` | built as mega65go does on Windows: the C65 ROM 910828 out of Cloanto's C64 Forever installer, patched with 920413.bdf from files.mega65.org, both checked by SHA-1; with cabextract 1.11 (cabextract.org.uk, built here), olefile 0.47 (GitHub) and the two scripts in `toolchain/tools/` (`msi-extract-cabs.py`, `bspatch.py`, part of this repository, taken over from [q4z1/MEGA65](https://github.com/q4z1/MEGA65)) |

Only the Amiga's **Kickstart ROM** is not on the net (it may not be passed
on): your own copy goes into the Amiga folder of the games (see
[The games folder](#the-games-folder)), where the launcher finds it by
"kick" in its name.

VICE, YapeSDL and Xemu are built anew when their version, pinned commit
or a patch changes (a `.stamp` beside the program). If a pinned commit cannot be fetched (not
pushed yet, or offline), the build that is there is kept with a warning.
`toolchain/setup.sh vice` (or `yapesdl`, `xemu`, `vamiga`, `rom`) does one
piece only. VICE finds its ROMs through the path it was built for, so
after moving the RetroDeck folder, delete `toolchain/vice/` and build
again.

## Into Steam and Game Mode

1. `./install-desktop-entry.sh` puts RetroDeck into the application menu,
   under Games, with its icon (`assets/icon/retrodeck.svg`, rendered to
   `retrodeck.png`; Steam takes it over as well).
2. In Desktop Mode, Steam → *Add a Game* → *Add a Non-Steam Game…* → tick
   **RetroDeck**. (Or add `retrodeck.sh` by hand.)
3. In Game Mode it is in the library under *Non-Steam*. For an external
   screen, set the game's resolution to *Native* or 1920×1080 in its
   properties; the launcher and the emulators follow the screen.

The controller layout in Steam can stay the default *Gamepad*.

## Controls

In the launcher:

| Controller | Keyboard | |
| --- | --- | --- |
| D-pad / left stick | arrows | choose a game; left/right change the system |
| LB / RB | Q / E, Tab | previous / next system |
| LT / RT | Page up / down | eight games up / down |
| A | Enter | start |
| Y | F | favorite (favorites come first) |
| X | X | the game's own options (see below) |
| Menu (Start) | M, F1 | settings |
| B | Escape | quit RetroDeck |

The hints follow what was used last: a key shows the keys (Enter, Esc, F,
X, M, Q / E) in the buttons' colours, a controller's button or stick its
buttons again. Without a controller at the start, RetroDeck starts with the
keys, and the header shows *Tastatur*.

In every emulator, **View** (pressed on its own) – or **F12** on the
keyboard – pauses the game and asks *"… beenden?"*: **A** or Enter ends it
and returns to the list, **B**, Esc or View / F12 again plays on.
**View + Menu held for a second** ends it without asking.

**View + X** – or **Print** (Druck) or **Shift+F12** on the keyboard – takes
a screenshot: the emulator saves the picture shown as the game's picture in
the list (`~/.local/share/retrodeck/screenshots/<system>/<file>.png`, see
[Title screenshots](#title-screenshots)), in place of the one there. Back
in the list, it shows the new one (*Screenshot gespeichert*). On KDE's
desktop Print opens Spectacle instead; Shift+F12 works everywhere.

**View + B** – or **Ctrl+F12** – records a video of the game, with only
its sound (see [Recording a game](#recording-a-game)).

F12 is the same in all emulators because RetroDeck's builds of them pass
it on (`toolchain/patches/*-retrodeck-f12.patch`, the Amiga front end
itself): they send the launcher, whose process id they find in
`RETRODECK_PID`, a `SIGUSR1`. Started without RetroDeck they keep F12's own
meaning. The screenshot works the other way round
(`toolchain/patches/*-retrodeck-screenshot.patch`): the launcher names the
file in `RETRODECK_SCREENSHOT`, and the emulator writes it for Print and
Shift+F12, and when the launcher, which sees View + X, sends it a
`SIGUSR2` – VICE and plus4emu what they show of the machine's screen, with
its border, Xemu its viewport, YapeSDL its 384 × 288, the Amiga front end
the picture shown at 736 × 574. What F12 did there before: VICE's menu (now on **F10**), YapeSDL's
and the Amiga front end's quit, a function key in plus4emu, and the MEGA65's
F13/F14 in Xemu.

The question comes from the launcher, so it looks the same for all emulators:
it freezes the emulator's processes (`SIGSTOP`), shows its own window in
front with the game's screenshot behind the question, and hides it again
and lets the emulator go on (`SIGCONT`) for B. What is pressed while the
question is up reaches the emulator afterwards as well, so B there may fire
once in a C64 or Plus/4 game.

| | VICE (C64, Plus/4) | Amiga | MEGA65 (Xemu) |
| --- | --- | --- | --- |
| Stick, D-pad | joystick | joystick port 2 | joystick |
| A | fire | fire | fire |
| B | fire | Space | fire |
| X / Y | – | Return / F1 | fire |
| Menu | VICE's menu (disks, reset, virtual keyboard) | P (pause) | – |
| Right stick, RT / LT | – | mouse, left / right button | – |
| View + LB / RB | – | previous / next disk in DF0 | – |
| View + Y | – | turbo on/off | – |
| View + X | screenshot | screenshot | screenshot (X fires as well) |
| View + B | recording on/off (B fires as well) | recording on/off | recording on/off (B fires as well) |

Disks load faster: the setting **Turbo beim Laden** (on by default) runs
the machine in warp while a drive works – VICE and YapeSDL while a drive's
motor runs or the 1551 is talked to, plus4emu while a drive's LED is lit
(Paradroid from a D64: 86 s of loading in 10 s), the Amiga while its drive
motor runs –
and back at normal speed half a second after it stopped. Music a game plays
while it loads is muted then (or too fast); switch the setting off for
such a game. VICE also warps through the autostart (its own
`AutostartWarp`), and the Amiga's drive always reads eight times as fast
as a real one, which leaves the sound alone (Flashback: 31 s to its first
screen instead of 46 s). Xemu stays as it is. On the Amiga, View + Y
switches warp on and off by hand. Its keyboard is the PC keyboard (also Steam's on-screen
keyboard, Steam + X); F11 switches fullscreen, F12 asks (see above).

### Recording a game

**View + B** – or **Ctrl+F12** on the keyboard – starts a video of the
game, and stops it again: two rising notes and a short rumble of the
controller say it runs, two falling notes and a long rumble that it stopped
(also when the game ends with it). The notes are the launcher's own sound
and stay out of the video. It goes to `~/Videos/RetroDeck/<game>
<date time>.mp4` (the videos folder from `~/.config/user-dirs.dirs`), at
60 frames a second, with **only the emulator's sound** – a film or music
playing beside it stays out. While the question *"… beenden?"* is up the
recording pauses; ending the game ends it. Back in the list RetroDeck says
*Aufnahme gespeichert*, or where the log is (`~/.cache/retrodeck/recording.log`).

It records with [gpu-screen-recorder](https://repo.dec05eba.com/gpu-screen-recorder)
from the toolchain: the screen the game is on through KMS (`-w DP-3`, or
the first screen), encoded on the GPU (VA-API), and the sound of the
emulator's PipeWire stream alone (`-a app:<name>`: `VICE`, `yapesdl`,
`PipeWire ALSA [plus4emu]`, `xmega65`, `retrodeck-amiga`, a PC game's
title). Reading the
screen through KMS takes `gsr-kms-server` a capability, set once as root –
without it, it asks for the password on every recording, which nobody
answers in Game Mode; `setup.sh` prints the line when it is missing:

```sh
sudo setcap cap_sys_admin+ep toolchain/bin/gsr-kms-server
```

Ctrl+F12 comes from the emulators (`toolchain/patches/*-retrodeck-video.patch`,
the Amiga front end itself): they send the launcher a `SIGUSR2`. View + B
is the launcher's; the Amiga front end leaves B alone with View held, in
the others B may fire once.

## Controllers

The **Controller** setting decides which controller plays: *Automatic* is
the one that pressed A on the game, or one controller by name (e.g. the Xbox
controller paired over Bluetooth). The emulator then gets to see only that
one: the others are hidden from it with `SDL_GAMECONTROLLER_IGNORE_DEVICES`,
and VICE and the Amiga front end are given its number. The Deck's built-in
controller is always hidden when another one plays, since its motion sensors
send all the time.

VICE reads controllers by raw button and axis numbers, which differ between
controllers (the Deck's own, Steam's virtual gamepad, an Xbox controller).
The launcher writes VICE's joystick map from SDL's controller mapping of the
controller in use on every start (`~/.config/retrodeck/vice/retrodeck.vjm`),
so A is fire and Menu is VICE's menu on all of them.

YapeSDL takes a controller's right stick and D-pad as the joystick, and A
as fire: the launcher hands it SDL's mapping of the controller in use with
the left stick on the right one's axes too (`SDL_GAMECONTROLLERCONFIG`),
and `YAPE_PADKEYS=off`, so the other buttons do none of Yape's own things.
Yape gets a `yape.conf` of its own (`~/.config/retrodeck/yape/Gaia/yapeSDL/`,
first copied from yours) in which every start puts the one controller on
both joystick ports (`ActiveJoystick = 0`); a Yape started otherwise keeps
your settings.

plus4emu reads the controller's raw axes, buttons and hats like VICE; the
launcher writes them from SDL's mapping into the keyboard map it hands
plus4emu on every start (`~/.config/retrodeck/plus4emu/retrodeck.cfg`, on
top of plus4emu's `p4_keys.cfg`): left stick and D-pad are the joystick in
the chosen port, A and B fire. That file also names the ROMs (a PAL
Plus/4 with 64 KB, as plus4emu's `P4_64k_PAL.cfg`). plus4emu keeps the rest
of its settings in `~/.config/retrodeck/plus4emu` (`PLUS4EMU_HOME`), not
in your `~/.plus4emu`.

*Joystick port* switches C64 and Plus/4 games between port 2 (most games)
and port 1 – for all of them; a game that wants the other port gets it in
its own options.

### A game's own options

**X** on a game opens its options: what this one game wants instead of the
settings. Each starts at *Vorgabe* (the setting, shown in brackets) and
steps through its own values; *Alles auf Vorgabe* clears them.

| | for | |
| --- | --- | --- |
| Plus/4-Emulator | Plus/4 | VICE, YapeSDL or plus4emu |
| Joystick-Port | C64, Plus/4 | port 1 or 2 (Boulder Dash reads port 1) |
| Amiga-Modell | Amiga | A500 OCS or ECS |
| Turbo beim Laden | Plus/4, C64, Amiga | yes or no (no for a game whose music plays while it loads) |
| Zweiter SID | C64 | none, $D420, $D500, $DE00 or $DF00: where a game's stereo music (2SID) expects the second SID |
| Screenshot nach | all | seconds until its title, for `--make-screenshots` |

They are kept in `~/.config/retrodeck/games.conf`, under the game's file
(`ZIP#file` for one in a ZIP): starting the game, its details (emulator,
joystick port, second SID) and its screenshot follow them.

In Game Mode, Steam shows every controller as a "Steam Virtual Gamepad" with
the same vendor and product; they cannot be hidden from each other by that,
so the emulators get the chosen one's index among those they see: VICE its
device number, the Amiga `--pad`, Xemu `RETRODECK_PAD`.

## Screens

A game always opens on the screen RetroDeck is on. In Game Mode there is
only one; on the desktop with several (e.g. two monitors on the dock),
the launcher finds the connector of its screen (DP-3, HDMI-A-1, …) and
starts the emulator with `SDL_VIDEO_DISPLAY_PRIORITY=<connector>`, which
makes that screen SDL's first: windows opened centered, and fullscreen,
go there (SDL 3.2 and later, also through sdl2-compat). Under Wayland SDL
names screens by their model only, so the connector is found through the
monitor's name in its EDID (`/sys/class/drm/card*-*/edid`); two monitors of
the same model cannot be told apart that way.

All emulators open centered: the Amiga front end and YapeSDL do anyway,
VICE is told with `-windowxpos/-windowypos`, and RetroDeck's copy of Xemu is
changed to (without it, KWin places Xemu's window where it likes).

The setting **Bildschirm** chooses the screen for RetroDeck itself:
*Hauptbildschirm* (the desktop's main screen) or a monitor. Changing it
moves the launcher there at once, and it opens there from then on.

The monitor is kept by its EDID, not by its connector: maker, product code
and serial number (`display = edid:BNQ-78ED-S7L04732019` in
`settings.conf`). A dock that restarts drops its screens for a moment and
names its connectors anew (DP-3 became DP-5); the monitor stays the same.
When it is not connected, RetroDeck opens on the main screen; when it comes
back, the launcher moves there again (also after a game). The main screen is
KDE's first in its output order (Wayland's `kde_output_order_v1`, the
*primary* screen of the display settings); SDL itself only knows the order
in which the screens appeared, so before this the launcher came up on the
second monitor. Without KDE (Game Mode has a single screen) SDL's first
screen stays. A connector in older settings becomes its monitor, or the
main screen if it is gone.

## MEGA65 games with data files

Some MEGA65 games load a big file from the SD card next to their D81:
Another World its `anotherw.dat`, Space Commander its `SPACE.SCP`. Their
READMEs say to copy both onto the card. RetroDeck does without that: it
starts Xemu with `-hdosvirt -hdosdir <folder>`, so that Hyppo's file
functions see a folder on the PC as the card. That folder is
`~/.cache/retrodeck/mega65-sd/<game>/`, with a link to every file beside the
D81 (or in its ZIP, which is unpacked whole – but for what is there for
people: PDFs, ePubs, music and pictures, 147 MB with Paradroid 65), also under its name in lower
case – the MEGA65 asks for `space.scp`, and Linux tells that apart from
`SPACE.SCP`. Files a game writes there stay in that folder.

A ZIP with several D81s is one game, named after the ZIP and started from
the first D81 by name; the others lie beside it on the card, for the game
to mount itself. Zak McKracken (MEGASPUTM) mounts `zak2.d81` and keeps its
saved games on `zaksaves.d81`; they stay in the unpacked folder until the ZIP
is replaced.

A D81 with no program on it, only data, is a save disk and not listed as a
game. FMR 65 lies unpacked in a folder of its own: `FMR65.D81` (German) and
`FMR65EN.D81` (English) are the games, and `FMR65SAV.D81` beside them is what
both mount as drive 9 from the card. Since the folder is not a ZIP, their
saved games end up in that file itself, not in the cache.

A ZIP may hold a D81 for the real machine and one made for Xemu, named
`…_XEMU.d81` (or `-XEMU`, ` XEMU`): the Xemu one is the game, its twin with
the same name before the last `_`, `-` or space is left out. Paradroid 65
has `PARADROID65_MEGA65.d81` and `PARADROID65_XEMU.d81`, the latter with a
border effect below the status line and the SID channels as Xemu shows them.

A D81 starts with its first program (`-autoload`), unless it holds one
named `…-XEMU`, made for the emulator: that one is copied to
`~/.cache/retrodeck/mega65-xemu/` and loaded straight into memory (`-prg`),
with the D81 in drive 8 for the files it loads. MEGATRO2 has such a
program beside the one for the real machine, whose raster bars and scroller
come out wrong in Xemu.

Xemu's virtual readfile put the data into the SD-card buffer but left the
F011 buffer mapped at `$DE00`, so Space Commander read the D81's sector
instead and reported a wrong `SPACE.SCP`; `patches/xemu-hdos-readfile-buffer.patch`
maps the SD-card buffer, as Hyppo does.

## PC games

A PC game is a native Linux program, started as it is, without an
emulator: in the PC folder a folder of its own, with the program named like
the folder (letters and digits compared, case aside: `two-planets/two-planets`,
`TwoPlanets/TwoPlanets.x86_64`, `game/game.sh`) and whatever it needs beside
it. The game is named after its folder ("Two Planets"), its size is all
of the folder's. It runs in its folder, with `--fullscreen`; a file
`<program>.args` beside the program says other arguments instead (words,
`"…"` for one with spaces, `#` a comment; an empty one: none).

To fit in, a game reads what RetroDeck's emulators read:

| | |
| --- | --- |
| `RETRODECK_PID` | F12 sends the launcher `SIGUSR1` (end it?), Ctrl+F12 `SIGUSR2` (record) |
| `RETRODECK_SCREENSHOT` | where Print, Shift+F12 and a `SIGUSR2` from the launcher (View + X) write a PNG |
| `RETRODECK_PAD` | the index of the one controller to play with |

and leaves View to the launcher. Its sound is recorded by the PipeWire
stream named like its title. Two Planets (`~/Games/Retro/PC/two-planets`)
does all of this.

## The games folder

The games live in one folder, `~/Games/Retro`, with a folder per system:

```
~/Games/Retro/
├── Plus4/     PRG D64 D81 T64 TAP
├── C64/       PRG D64 D71 D81 G64 T64 TAP CRT
├── Amiga/     ADF ADZ DMS – and your Kickstart ROM (a .rom or .bin with "kick" in its name)
├── MEGA65/    PRG D81 – with the files a game loads from the SD card next to its D81
└── PC/        a folder per game, with its program named like the folder (two-planets/two-planets)
```

All of them also inside ZIP archives, and in subfolders up to three levels
deep. A MEGA65 game's ZIP is unpacked whole when it starts, so its data
files (Another World's `anotherw.dat`, Space Commander's `SPACE.SCP`) come
along.

[make-games-folder.sh](make-games-folder.sh) lays out this structure
anywhere, e.g. on an SD card:

```sh
./make-games-folder.sh ~/Games/Retro             # the folders only
./make-games-folder.sh --use /run/media/deck/SD/Retro   # and library.conf points there
```

`--use` replaces the folder in library.conf's lines for the five systems
that end in `/Plus4`, `/C64`, `/Amiga`, `/MEGA65` or `/PC` (options like
`exclude=` stay); other lines stay as they are. Then Menu → *Bibliothek neu
einlesen*.

## The library

[library.conf](library.conf) says which folders hold which system's games,
searched three levels deep, and can name more folders:

```
plus4   ~/Games/Retro/Plus4
c64     ~/Games/Retro/C64
amiga   ~/Games/Retro/Amiga
mega65  ~/Games/Retro/MEGA65
pc      ~/Games/Retro/PC
```

ZIP archives are looked into, unless they lie unpacked next to themselves
(beside the ZIP or in a folder named like it), so a game is not listed
twice. TOSEC names become title and details ("Lotus Esprit Turbo
Challenge", "1990 · Gremlin"); an 8.3 name cut from its folder's takes the
folder's ("anotherw.d81" in `AnotherWorld/` is "Another World"); Amiga disks
named "… (Disk 1 of 3)" become one game. Other disks of a game, which are
no game of their own (a second or a save disk), can be left out with
`exclude=`. A screenshot is shown if there is a `<name>.png` next to the file
or a `screenshots/` folder beside it or up to two levels above.

After changing the file: Menu → *Bibliothek neu einlesen*.

### Title screenshots

```sh
build/bin/retrodeck --make-screenshots                                  # for every game without one
build/bin/retrodeck --make-screenshots --system 0 --select 1 --seconds 9  # one game anew
```

runs each game without a screen or sound for some seconds of its time and
keeps its last picture in `~/.local/share/retrodeck/screenshots/<system>/<file>.png`,
which the list then shows (before a `<name>.png` or `screenshots/` folder
beside the game). VICE (also for Plus/4 games) runs in warp for a number of
cycles and writes the PRG straight into memory (`-autostartprgmode 1`), Xemu
runs headless and as fast as it can, the Amiga in real time, a PC game in
real time with SDL's offscreen video, asked for its picture by `SIGUSR2`
at the end. The defaults
are 25 s (C64, Plus/4), 30 s (MEGA65), 40 s (Amiga) and 8 s (PC); a game whose title is
earlier or later, or comes and goes with a demo, gets its own time in its
options (*Screenshot nach*; Paradroid: 9 s), and `--seconds` overrides all. Titles behind a question (Another World's code wheel) are
out of reach this way: there, take one in the game (View + X, Print or
Shift+F12, see [Controls](#controls)), which replaces the picture. The list cuts a frame in one colour off the
pictures, such as the black around Xemu's.

## Files

| Path | What |
| --- | --- |
| `src/launcher/` | the launcher: list and screens (`main.cpp`), library scan (`library.cpp`, `zip.cpp`), controllers (`pads.cpp`), screens (`displays.cpp`), command lines and processes (`emulators.cpp`), settings |
| `src/amiga/main.cpp` | the Amiga front end on the vAmiga core |
| `src/common/` | text (stb_truetype), shapes and images, shared by both |
| `third_party/stb/` | stb_truetype, stb_image, stb_image_write (public domain), pinned commit in `VERSION` |
| `assets/fonts/` | Rajdhani and Titillium Web (SIL Open Font License, licence texts beside them), from [google/fonts](https://github.com/google/fonts) |
| `~/.config/retrodeck/` | settings, favorites, a game's own options (`games.conf`), VICE's settings (`vice/sdl-vicerc`), YapeSDL's (`yape/Gaia/yapeSDL/yape.conf`), plus4emu's (`plus4emu/`) |
| `~/.cache/retrodeck/` | games unpacked from ZIPs (anew when a ZIP is replaced), `last-run.log` (the emulator's output of the last start), `recording.log` (gpu-screen-recorder's of the last recording) |
| `~/Videos/RetroDeck/` | recordings of games |

For checking things without a screen:

```sh
build/bin/retrodeck --dry-run --system 2 --select 0       # how that game would start
SDL_VIDEODRIVER=offscreen build/bin/retrodeck --window 1920x1080 --screenshot shot.png
```

## License

RetroDeck is free software under the [GNU General Public License v3.0](LICENSE)
or later.

What it uses keeps its own license: the vAmiga core (MPL-2.0, its CPU Moira
MIT), linked into `retrodeck-amiga`; stb (public domain); the fonts (SIL Open
Font License, texts in `assets/fonts/`). VICE, Xemu and YapeSDL (GPL-2.0) and
gpu-screen-recorder (GPL-3.0) are programs of their own that RetroDeck builds and starts; the patches in
`toolchain/patches/` change Xemu and are under its license. ROMs are not part
of RetroDeck: the MEGA65 ROM is built on your machine from Cloanto's
installer, and the Kickstart is your own copy.

## How this was made

Ideas, design and direction come from decades of programming experience; the
implementation made intensive use of AI ([Claude](https://claude.ai) by Anthropic).
