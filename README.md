# nx2-relink

Makes a **Nintendo Switch 2** game you own into a homebrew program (`.nro`) that runs it on a **Switch 2**: the game's own code,
relinked, not emulated.

A fork of [nx-relink](https://github.com/Olmectron/nx-relink), which does the same for Switch games on a Switch.

> [!CAUTION]
> **Experimental software. Use it at your own risk.**
> This runs unofficial code on your console. Games can crash or freeze, saved data can be lost or corrupted, files on your SD
> card can be damaged, and running homebrew at all can have consequences with the console's maker, a ban included. It is provided
> "as is", with no warranty of any kind. **The authors take no responsibility** for any damage or loss: to your console, your card,
> your data or your accounts. If that isn't acceptable to you, don't use it.

> [!IMPORTANT]
> **Use your own backups only.**
> This project contains no games, no keys and no Nintendo files, and it won't get them for you. It works only with dumps of games
> you own, made by you from your own console. Nothing leaves your computer or your card. Don't ask for game files here, and don't
> post them: such issues are closed.

> [!TIP]
> **A game crashed or didn't start? There is a file for that.**
> After a run that ended badly, the port writes **`crash.txt`** in its own folder of the SD card:
>
> **`/nx2-relink/<name>/crash.txt`**  (`<name>` is the port's short name)
>
> It says what happened (with the console's own error code, when it gave one) and has the end of that run's log. **Open an issue
> and attach that file** (and `log.txt`, beside it), with the game's name and version: that is everything needed to look into it.
> It is plain text you can read before sending, and has no account or serial number in it.

<p align="center"><img src="docs/window.png" alt="The nx2-relink window: choose the game, the card, and press Build and install" width="760"></p>

## What it does

A Switch 2 game is already code for the Switch 2's processor, and its own SDK already drives that console's display, graphics
processor and sound. Nothing is translated: the game's modules run as they are, and what surrounds them is replaced.

| Part of the game | What happens to it |
|---|---|
| Code (`main`, `sdk`, `subsdk*`) | Kept whole and mapped by the console's loader, or relinked into the `.nro` (the tool decides which, by the game) |
| `rtld`, the console's loader | Replaced by the port's own |
| System calls | Pass through the port first, which answers them or lets them through |
| The game's files (RomFS) | Served from the SD card |
| Saved data | A folder of the SD card |
| Mods | Optional: loose files in a folder of the SD card, laid over the game's own when it starts |
| Memory | Left to the console: the game takes it as it asks for it |
| Graphics and sound | The game's own SDK, on the console's real drivers |

## Compatibility

No list of games is kept here. This is an early release, and nothing in the tool is written for a particular game: what differs
from one game to the next is read from the game itself, so a game that was never tried has a fair chance.

**How it was tried.** A few commercial Switch 2 games, from NUP dumps with their updates, built with this tool and run on a
Switch 2 with **kaiHEN 20261117.1**: games of SDK 20 and of SDK 22, some from their menus into a new game (one of them saving
and loading a saved game), others to their title and first screens.

> [!NOTE]
> **Compatibility has been tried with kaiHEN 20261117.1 only.** A port leans on things that are kaiHEN's own (its loader
> service, the memory it leaves a program), which another version may do differently. If you use another version, say which in
> your report.

**What is decided by the game, with nothing to set:**

- **Packing.** A module packed as LZ4 or as `ZBIC` (system 22 and later) is read either way.
- **Modules.** A game that loads none of its own as it runs has all its modules kept whole, as on its console. One that loads
  some (through `nn::ro`; one of those tried loads 36) has only the modules that must be whole kept so, to leave the loader
  room for the rest. Both kinds were tried.
- **Memory.** No amount is set aside or guessed for a game: it takes memory from the console as it asks for it. A game whose
  own table of heaps keeps part of the console's memory apart from its heap is told of the console's full figure, as it sizes
  itself by it; any other is told of what the port really has.
- **Updates.** The newest program, and each update's files over the game's.

**Not every game will run.** When one doesn't, the port leaves `crash.txt` in its folder on the card
(`/nx2-relink/<name>/crash.txt`): open an issue with that file, the game's name and version, and your kaiHEN version.

**The tool tells you when it can't take a game.** Before building, it checks every module of the game's program:

- A packing it doesn't know: `NOT SUPPORTED YET`, with the module's name. Nothing is wrong with your dump; a later release
  may open it. (LZ4 and `ZBIC`, the two met so far, are both read.)
- A damaged dump: which file, and how. One case is named outright: a folder copied over FTP in "ASCII" or "Auto" mode arrives
  damaged in the files that have no extension (`main`, `sdk`, `subsdk0`). Copy the `exefs` folders again in **binary** mode.
- A Switch game's program: that is nx-relink's.

## What you need

- A Switch 2 that runs homebrew. This was made and tried with **kaiHEN 20261117.1**, and with no other version: the homebrew
  menu started over a game (hold R while starting it). A port needs the whole of the console's memory and kaiHEN's loader
  service.
- Your game's dump: a **NUP** container, or a **folder** of its loose files. No keys are needed: these dumps aren't encrypted.
- A computer with Python 3.10 or newer, [devkitPro](https://devkitpro.org/wiki/Getting_Started) (devkitA64 and switch-tools,
  from the `switch-dev` group), and [ounce-devkit](https://github.com/ouncebrew/ounce-devkit) installed into it.
- A way to put files on the console's card: the card in your computer (the fastest, for a game's gigabytes), or an FTP server
  on the console (port 5000).

> [!IMPORTANT]
> **Which game you start the homebrew menu over matters.** To the console, a port *is* that game, and it has what that game's
> own description allows, not what its own game was made for. Three such things are known:
>
> - the **memory for graphics** the console keeps for the program;
> - its **system resource**: without any, a program can't map memory as it runs, which some games do from their start
>   (for this one there is a highly experimental way around, `--vamm`, below);
> - the **system services** it may open.
>
> **Services are stood in for.** When the console refuses the host game a service that the port's game asks for, and the
> service is one a game can run without (the network and its sockets, online data, amiibo, friends, parental controls, play
> reports and the like), the port answers in its place: every request is "done", with nothing in the answer, and the network
> is "down". What the game does with that service won't work; the game itself goes on. `log.txt` has a line for each:
> `THE PORT STANDS IN FOR "<service>"`. This only happens when a service is refused: with a host game that has it, the game
> talks to the console's own.
>
> **What can't be stood in for:** the services of the graphics processor, the display, the controllers and the game's files,
> and the two memory figures above. A port whose game needs one of those and whose host game lacks it ends at its start, or as
> it runs, and its report says which. Games made with an older graphics path (some "Switch 2 Edition" releases) need a host
> game of the same kind.
>
> **Start the homebrew menu over the same game the port was made from, whenever you can**: it has exactly what the game
> needs. Otherwise try another game, a large and recent one for choice.
>
> `log.txt` (and so `crash.txt`) says near its start what the host game had and what the port's game was made for, and names
> a service the console refused. The tool says the game's own figures when it builds a port.

Then, in this folder:

```bash
python nxrelink.py setup
```

checks all of the above, installs the Python packages that are missing (`lz4`, `zstandard`, `Pillow`), and says where to get
whatever it can't install itself.

## Use

With a window:

```bash
python nxrelink.py
```

Choose the game, the card, and press **Build and install**. The bottom of the window always shows the step, a bar, and in long
copies the speed and the time left.

From a terminal, everything in one go:

```bash
python nxrelink.py make game.nup --name mygame --sd E:
python nxrelink.py make game.nup --name mygame --ftp 192.168.0.100:5000
python nxrelink.py make "dump folder" --name mygame --update "update folder or nup" --ftp 192.168.0.100:5000
```

| Command | What it does |
|---|---|
| `setup` | Checks what the tool needs; installs the Python packages that are missing |
| `make <game.nup \| folder>` | Checks the dump and builds the port; with `--sd` or `--ftp`, installs too |
| `install <name>` | Puts a port already built on a card |
| `identity <name>` | Gives a port the name, version and icon the homebrew menu shows |
| `remake [<name> ...]` | Builds every port again (or the ones named) with this version of the tool, from what was kept of each: no dump is needed. With `--sd` or `--ftp`, copies each one's program to the card. **For after you update the tool**; the window has it too, in **My ports** |
| `list` | The ports already built |

Options of `make`:

| Option | For |
|---|---|
| `--update <nup \| folder>` | An update kept apart from the game, laid over it |
| `--name <name>` | The port's short name: its folder on the card |
| `--title`, `--version`, `--icon <picture>` | What the homebrew menu shows; by default, the game's own, if the dump has them |
| `--sd <drive>` or `--ftp <host>` | Installs on the card in this computer, or over the network |
| `--nro-only` | Only the program (`.nro`) is copied: the game's files are on the card already. For a port built again |
| `--sd-format auto \| fat32 \| exfat` | On FAT32 a RomFS of 4 GB or more goes in parts of 2 GB; on exFAT, in one file |

Every file copied is read back from the card and compared with what was sent. The game's files aren't extracted to the
computer: their image is made from the dump as it is sent.

### Dumps and updates

A folder is read in any of these shapes (a folder that holds only another folder is opened by itself):

| Folder | What it is |
|---|---|
| `exefs/`, `romfs/` | One dump: the game, or an update |
| `base/exefs`, `base/romfs` | The game |
| `updates/<version>/exefs`, `.../romfs` | Its updates, each in a folder named by its version number |

Updates are applied as the console applies them: the program is the newest one's, and the files are the game's with each
update's over them, in order of version. The same goes for the packages inside a `.nup`. Add-on content (DLC) isn't installed yet.

`python tools/game2.py info <dump>` says what a dump has and what a port would take from it, without building anything.

### Name, version and icon

They are taken from the dump when it has them. When it hasn't (older `.nup` files, folders), the port shows the dump's file name
and no icon. Give it whatever you like:

```bash
python nxrelink.py identity mygame --title "My Game" --version "1.2.0" --icon picture.png --sd E:
```

or take the game's own from the console, if the game has been used on it (installed, or with its card in), in two steps with
the port opened once in between:

```bash
python nxrelink.py identity mygame --ftp 192.168.0.100:5000
```

### On the console

- The ports show in the homebrew menu, all together in the folder `nx2-relink`.
- Start the homebrew menu **over a game**, not from the album.
- Leaving a port returns to the HOME menu.
- After a port ends with an error, starting the homebrew menu again at once can leave a black screen. Start the host game
  normally, close it, and then start it again holding R.

## What is on the card: saves, logs, the crash report

A port is two things on the SD card: its program, **`/switch/nx2-relink/<name>.nro`**, which the homebrew menu lists in the folder
`nx2-relink` with nothing else around it, and a folder at the card's root, **`/nx2-relink/<name>/`**, with everything else of it:

| In `/nx2-relink/<name>/` | What it is |
|---|---|
| `romfs.bin` (or `romfs.bin.00`, `.01`, ...) | The game's files |
| **`save/`** | **The game's saved data** |
| `cache/` | The game's cache storage, if it keeps one: a folder for each of its numbers |
| **`crash.txt`** | **Written when a run ended badly: the file to send with a report** |
| `log.txt`, `log.prev.txt` | The log of the last run, and of the one before |
| `debug` | If this file exists (empty will do), the log is the detailed one |
| `nvnnative` | If this file exists, the game's graphics driver is left unwatched: something to try for a game that doesn't start. The log then has no line of how fast the game runs |
| `vamm` | **Highly experimental.** If this file exists, a port started over a game that has no system resource gives its game the memory it maps as it runs (see *Highly experimental: a game that maps memory, under a game that has no system resource*) |
| `saveslots` | Optional: which save folders the game sees, by name (`slot_01`, several on separate lines) or how many (`2`). The others are moved, not deleted, to `save.archive/`, and a name brings its folder back from there |
| **`mods/`** | **Optional: files of yours that the game gets in place of its own (below)** |

**Saved data.** A port keeps its saves in `/nx2-relink/<name>/save/`, as loose files, exactly as the game writes them.
They are **apart from the console's own save data**: a port doesn't read or touch the saves of the installed game, and the
installed game doesn't see the port's. To back a port's saves up, copy that folder; to start over, delete it. Deleting a port's
folder deletes its saves with it.

The port's `.nro` keeps the game's code packed at its end and reads it from there as it starts: copy the file whole, and keep it
where you start it from.

Building a port again doesn't touch any of this: install it with `--nro-only` (or "Copy only the program" in the window) and
only the `.nro` is replaced.

Earlier installs kept these elsewhere: in `/nx2/` before 0.1.0 (saves in `/nx2/save/<name>/`), and in `/switch/nx2-relink/<name>/`
in 0.1.0 and 0.1.1. Installing the port again with this release moves its files and its saves to the new folder; nothing is
copied again.

**When a game doesn't work.** `log.txt` always notes what usually ends a game: a request the system refuses, a module the loader
refuses (`[ro] ... REFUSED`), the SDK's own closing message. When a run ends with an error (or was still running when the console
was turned off), the next time the port starts it writes `crash.txt`: what ended it, the console's error code for it when there
is one, and the last lines of that run's log. Attach it to an issue, with the game's name and version.

Error codes seen so far: `2168-0000` an instruction the processor doesn't know, `2168-0001` code that isn't there, `2168-0002`
data that isn't there, `2168-0003` a misaligned access, `2168-0006` the game stopped itself, `2168-0008` a system call the
console refuses.

For a harder case there is a **detailed log**: `--long-log` when installing, or an empty file named `debug` in the port's folder.
It is much slower, since each line is on the card before the game goes on.

## Mods: replacing a game's files (work in progress)

A file put in the port's folder under **`mods/`**, at the path it has inside the game, is what the game gets in place of its own
file of that path, from the next time it is started. Nothing is built again and the game's image isn't touched:

```
/nx2-relink/<name>/mods/Tex/Some_Texture.bntx.zs      in place of the game's  Tex/Some_Texture.bntx.zs
```

- **It is optional.** With no `mods/` folder, or nothing in it that the game has, a port runs exactly as it did before.
- **To take a mod out**, delete its file from `mods/`. The game's own file was never changed.
- **A file the game hasn't** is added when the game has the folder it is in. One in a folder the game hasn't is left out,
  and the log says so.
- **The file must be in the form the game expects**, its packing included: the port passes it on as it is. Some games also
  keep a table of every file's size, and a replacement larger than the original may need that table replaced too. That is the
  game's own matter, and its modding community's.
- **The log tells you it worked.** `log.txt` begins with one `[mods]` line for each file laid over the game's, and has another
  the first time the game reads each one.

The game's paths are those of its dump: `python tools/game2.py info <dump>` and the dump's own `romfs/` folder show them.

### The mods manager

Files don't have to be copied by hand. A mod can be a folder of its own, kept on the card in **`/mods`** at its root, and put
on a port or taken off it with the tool: the Mods page of the window, or `python nxrelink.py mods ...`.

```
/mods/<mod>/mod.json     {"name": "...", "game": {"title_id": "...", "title": "..."}, "version": "1.0",
                          "author": "...", "description": "...", "requires": ["<another mod's folder>"]}
/mods/<mod>/files/...    its files, each at the path it has in the game
```

| Command | What it does |
|---|---|
| `mods ports` | The ports on the card, and how many mods each has on |
| `mods list [<port>]` | The mods on the card; with a port: which are for its game, which are on, which overlap |
| `mods send [<mod> ...]` | Mods of the folder `mods` beside the tool copied to the card's `/mods` |
| `mods apply <port> <mod> ...` | These put on, added to the ones that are on |
| `mods remove <port> <mod> ...` (or `--all`) | These taken off |
| `mods set <port> [<mod> ...]` | Exactly these on, in this order |
| `mods delete <mod> ...` | Mods removed from the card's `/mods` (taken off first) |

Each takes `--sd <drive>` or `--ftp <host>`. `python nxrelink.py mods help` says the rest.

- **Putting a mod on copies its files** to the port's `mods/` folder; which mods are on, and which files each put there, is
  kept in the port's `mods.json`, so taking one off removes its own files and no others.
- **Several can be on at once.** Two with a file at the same path overlap: the game gets the file of the one put on last, and
  the other's comes back when that one is taken off.
- **A file is known to be on the card by its size.** A mod changed without any file's size changing is sent or put on with
  `--again` ("Copy every file again" in the window), which copies every file of the mods named.
- **On the console itself:** `modmanager/` is the source of **nx2-mods**, a program for the homebrew menu that puts the mods of
  `/mods` on a port and takes them off, with the same files and records as the tool. Its own README says how it is built and
  what it does. It decides by size alone: it has no "again".

### Code in a port (hooks)

A port can also be built with C sources of your own that run in the game: `make ... --also <file.c>` (more than once for
several; the window has them on its Advanced page). Each names a function with `NX2_HOOKS(fn)`, which the port calls once
before the game starts, and which may change which function a table of the game's points to; nothing of the game's
instructions is changed. [`runtime/nx2_hook.h`](runtime/nx2_hook.h) is what such a source may use: a checked swap of a table's
slot, the address of a place in a module, the log, and `nx2_hook_on("name")`, which says whether the file
`mods/Code/<name>` is in the port's folder, so that a mod can carry the switch for a change. The sources are kept with the
port and built in again when it is; `--also none` leaves them out. A source is written for one version of one game.

**Hook files: code from the card, with nothing built again.** The same kind of source can be built as a file of its own,
which a port loads as it starts:

```
python nxrelink.py hooks build my_change.c -o my_change.nxh --port <name>
```

Put `my_change.nxh` in the port's folder under `mods/Code/` (a mod carries it as `files/Code/my_change.nxh`, and the mods
manager puts it there and takes it away like any other file of the mod). The port maps it through the console's own loader
service, as it maps the game's modules, and calls its function before the game starts. The file says which game and which
version of it it was made for (`--port` takes both from a port built on this computer): any other port refuses it, and its
log says why, as it says for every file it uses. A hook file has no C library of its own (`memcpy`, `memset`, `strlen`,
`strcmp` and `math.h` are there, and `nx2_hook.h`'s functions); a port takes four at most. The mods managers mark a mod with
such a file as one that **runs code in the game**.

## Advanced options

> [!WARNING]
> **These are risky to change.** They change what the game is given when it runs. A wrong value can make a game that worked stop
> at its start or while it loads. The defaults are what every game tried runs with: leave them alone unless a game needs
> something else, change one at a time, and say what you changed if you report a problem. They are used at your own risk.

| Option of `make` | Default | What it does |
|---|---|---|
| `--memory <MB>` | by the game | How much memory the game is told there is. From `2048` to `8992`; anything else is refused |
| `--whole auto \| all \| none \| <names>` | `auto` | Which modules are kept whole, as on the console, and which are relinked |
| `--long-log` | off | The port writes its detailed log from its first run |

The window has the same under **Advanced**, with a confirmation before a port is built with any of them changed.

**Memory.** No amount has to be known for each game, and none is guessed. The port sets nothing aside: when it starts it gives
back to the console nearly all the memory it received, and the game takes it as it asks for it, as on its console. The one number
is the most the game is told there is. The console gives an application about 9100 MB; the homebrew loader and the port keep
400 to 700 of them, by the size of the game's program. By default a game is told of what is left less 400 MB, and of 8192 at
most: some games take all they are told of and then need a little more. One kind of game is told of more, the console's own
8992: a game whose own table of heaps (read from its files when the port is made) keeps a stretch of address space apart from
its heap. Such a game sizes its heap by the console's full figure, and with less its heaps don't fit. A number you give is
used as it is: a smaller one makes a game that sizes itself by it take less; a larger one than there is is cut down to what
there is. **A game that closes itself or aborts right at its start may want more: try 8992.**

**Whole modules.** The console's loader maps eight images for a program. A game that loads no modules of its own as it runs has
all of them kept whole (`auto` does this). One that does load some has only the ones that must be whole kept so (`main` and
`sdk`, and those with thread-local storage), and the rest relinked, so that there is room for the ones it loads. A game with
more modules than fit won't run this way, and its log says so.

## Experimental: a game without a port (kaiHEN LayeredFS)

> [!WARNING]
> **Experimental, and off unless you ask for it.** Without `--layeredfs`, `make` builds a port exactly as described above. This
> way was tried with a few games only. Use it at your own risk, and back up your saves first.

`make ... --layeredfs` builds no port. The game's code and files go on the card as they are, with a small program,
**"<name> (direct)"**, in the folder `nx2-relink` of the homebrew menu. Opened from there, it:

1. puts back what an earlier start of any such program moved (one game is in another's place at a time);
2. picks an installed game to run in place of: the game itself if it is installed (then its saves are its own); else the game
   the homebrew menu was started over, if it is of the same kind; else another installed game of that kind;
3. moves the game's code (`exefs/`) and files (`romfs.bin`) into `sdmc:/kaihen/contents/<that game>/` (renamed on the card,
   not copied), setting aside any mods that game had there;
4. the first time a game is used so, copies its saves to `sdmc:/nx2-relink/.donor-saves/`, read-only;
5. asks the console to start that game. kaiHEN's LayeredFS gives it this game's code and files, and the console runs the game
   itself: its own graphics driver and shaders, nothing translated.

Opened with **B** held, the program only puts everything back.

**If something goes wrong**, two files say where:

| File | What it says |
|---|---|
| `/nx2-relink/<name>/layered-log.txt` | Written by the program each time it is opened, step by step: what it put back from an earlier start (or why it couldn't, and then it stops there); the installed titles it found, the one the homebrew menu was started over, and the one it chose (or that there is none of the right kind); the saves it copied; what it moved, or why it moved nothing (for example, the game's files in 2 GB parts instead of one `romfs.bin`); and what it asked the console to start, with the result. A log that ends early ends at the step where the program stopped |
| `/kaihen/layeredfs/status.txt` | Written by kaiHEN when a game starts: whether LayeredFS is on, and the folder the last game's code and files were read from. It should name the folder of the game that was chosen |

Send both with a report.

| | A Switch 2 game (NUP or folder) | A Switch game (NSP) |
|---|---|---|
| Port (the default) | yes | no: not in this tool |
| `--layeredfs` | yes, in place of an installed Switch 2 game | yes, in place of an installed Switch game (one with no Switch 2 Edition) |

The program is always built for a Switch 2. A Switch game's NSP is opened with your console's keys (`~/.switch/prod.keys`, or
`--keys`); its update can be given with `--update`; DLC isn't given to a game run this way.

**What is experimental about it:**
- It needs **kaiHEN 20261128.1 or later**, whose LayeredFS can replace a game's code, and an **exFAT** card (the game's files are
  one file of several GB).
- The game runs with the installed game's description (its `main.npdm`, which the console checks and can't be replaced): its
  permissions, its memory for the system, its main thread. A game that asks for something that one doesn't have may not start.
- **Saves:** the console knows the game as the installed one, so the game saves into that game's saves. They are copied to the
  card first, read-only, but nothing more protects them. A game run in its own place keeps its own saves.
- That the console starts the chosen game by itself, after the program asks, hasn't been tried on every setup: if it doesn't,
  open that game from HOME yourself, without R.
- While a game is in another's place, its port (if it has one) has no files: the two share `romfs.bin`. Open the program with B
  held to put it back.

In the window: tick it in **Advanced** to allow it; each build then asks the method (a port stays the default). A Switch game's NSP is built this way only, once it is allowed.

## Highly experimental: a game that maps memory, under a game that has no system resource (`--vamm`)

> [!CAUTION]
> **Highly experimental. Use at your own risk.** This was written against one game on one console in one evening
> (2026-12-01, system 20.0.0): the port of **The Legend of Zelda: Ocarina of Time** for Switch 2, with the homebrew menu
> started over **Donkey Kong Bananza**, which has no system resource. That is the only pair it was tested with. There it took
> the game from ending at its start to running at 56 to 58 pictures a second. It has not been played for long, and it has not
> been tried with any other game, nor started over any other game. It is off unless you ask for it. A game run this way may be refused memory where it would not be on its console, and
> may then end, misbehave, or lose what was not saved. **Back up your saves first.** Everything in the notice at the top of
> this page applies. The sure way is still to start the homebrew menu over a game that has a system resource.

**When it is for you.** A port ends at its start with a data abort, and near the top of its `log.txt` or `crash.txt` there is:

```
[nx2] memory the system keeps for a program's own mappings ("system resource"): the title this was started over has 0 MB;
      the game was made for 48 MB. THERE IS NONE: ...
```

and the log ends at `_ZN2nn2os21AllocateAddressRegionEPmm`. If the title the port was started over has a system resource, this
does nothing at all: the game's own SDK is left to it.

**How to turn it on.** Any one of:

```bash
python nxrelink.py install mygame --nro-only --vamm --ftp 192.168.0.100:5000    # a port already on the card
python nxrelink.py make game.nup --name mygame --vamm --sd E:                    # a new port
python nxrelink.py remake --vamm --ftp 192.168.0.100:5000                        # every port built here
```

- in the window: **Advanced**, "let the port give the game the memory it maps as it runs", then install as usual;
- or by hand: an empty file named `vamm` (no extension) in the port's folder, `/nx2-relink/<name>/`.

The port must be built with this version of the tool or later (`remake` does that for a port built before). To turn it off,
install with `--no-vamm`, or delete the file. When it is on and in use, the log says so:

```
[vamm] <folder>/vamm is there: the title this was started over has no system resource, so the game's stretches of
       address space are given by the port
```

### What was wrong

To the console a port *is* the game the homebrew menu was started over, with that game's allowances. One of them is its
**system resource**, a figure in that game's description (`main.npdm`, at 0x14). A program whose title has none is refused
the system call `MapPhysicalMemory` by the kernel: it cannot have memory put at an address of its choosing while it runs.

Some Switch 2 games take a large part of their memory exactly that way. Their SDK calls it *virtual address memory*: the
game reserves a stretch of addresses (`nn::os::AllocateAddressRegion`) and has memory put into it page by page as it goes
(`nn::os::AllocateMemoryPages`, which is `MapPhysicalMemory`). The game this was written for keeps 2802 MB of its 8992 MB
for that, by its own table of heaps (`VirtualAddressMemory` in its `HeapDef` file).

How the crash was found: the game's `sdk` module was unpacked from the port's kept files and disassembled.

- As the SDK starts, `nn::os::detail::VammManager::InitializeIfEnabled` asks the kernel for the system resource
  (`GetInfo` 16). When the answer is 0 it sets nothing up, and the manager's field at 0x40 stays null.
- `VammManager::AllocateAddressRegion` reads that field without a check and reads through it. With a null there, that is the
  data abort, at the game's first reservation. The crash report ends on that call.

So the game doesn't get as far as being refused memory: its SDK falls over on the missing manager.

### How it works

Nothing in a port can call `MapPhysicalMemory` for a title that has no system resource, and the description that says so is
checked by the console and can't be replaced. What a program *can* always do is make its own heap larger (`SetHeapSize`),
and the memory it then gets is at addresses that follow on from the heap it has. The port already answers the game's imports
by name, so, when the file is there and the kernel says there is no system resource:

1. The four functions the game imports, `nn::os::AllocateAddressRegion`, `AllocateMemoryPages`, `FreeMemoryPages` and
   `FreeAddressRegion`, are bound to the port's own (`runtime/svc.c`, `nx2_vamm_override`) in place of the SDK's.
2. **Reserving** hands out addresses in the heap's part of the address space, just after the game's own heap. Nothing is
   taken from the kernel yet. Up to 8192 stretches are noted, in the order of their addresses; a new one goes in the lowest
   gap it fits (aligned to 64 KB, or to 2 MB when it is 2 MB or more, as the SDK aligns them), so that what is in use stays
   low.
3. **Asking for pages** makes the kernel's heap larger, far enough to reach the last page asked for. The heap's new pages
   are zeroed by the kernel, as mapped pages are.
4. **Giving pages back** clears them and keeps them: the heap can't have a hole made in it. A stretch given back frees its
   addresses for the next that fits.
5. Once a stretch has been handed out, the game's own heap can't change size (the stretches come after it): a later
   `SetHeapSize` of another size is refused.

The log has a line for the first calls of each kind, for every refusal (thinned out when there are many), and from time to
time the sums:

```
[vamm] now: 4701 stretches, 2539 MB of addresses in them, 2522 MB of those asked for as pages; the heap is 2640 MB larger for them
```

### What it can't do

- **It gives no more memory than there is.** The process has some 9146 MB; the port keeps about 314 MB and the game's heap
  took 6190 MB, which leaves about 2640 MB where the game's table expects up to 2802 MB. When that runs out the kernel
  refuses, the game is told "no memory", and the log has `REFUSED by the kernel: no more memory`. The game this was written
  for was refused 23 times in a few minutes and went on; another may not, and nobody has seen what this one does after an
  hour. (A game started over a title that *has* a system resource meets the same ceiling: see *Memory* under *Known limits*.)
- **Memory is taken up to the highest page in use, and never given back.** A game that reserves much and fills little would
  pay for all of it. The one tried fills nearly all it reserves (2522 of 2539 MB), so this cost it about 120 MB; another may
  be far worse off.
- **Only what the game imports is answered.** Code inside the SDK that uses its manager directly still finds it missing.
  None was met in the game tried.
- **It does nothing for the other allowances of the title the port is started over:** the memory for graphics ("remote
  memory") and the services stay that title's. The log says what there is of each.
- **Tested only with the Ocarina of Time port started over Donkey Kong Bananza,** on one console, with one version of the
  system and of kaiHEN. The figures above are from that. The case of the file being there under a title that *has* a system
  resource (where it should do nothing) was not run on a console.

**If it goes wrong**, send `crash.txt` (or `log.txt`) as usual: the `[vamm]` lines in it say how far it got.

## Known limits

- **Few games tried.** A game may build and still not start: report it with its `crash.txt`.
- **Add-on content (DLC)** isn't installed.
- **Host game.** To the system, the running application is the game the homebrew menu was started over, and what a program
  may have is that game's, not the port's: its memory for graphics, its system resource, the services it may open (see *What
  you need*). The port stands in for the services a game can run without; nothing in a port can give the rest.
- **Memory.** A port keeps some 430 MB of the console's memory for itself (the game's program is held twice while it runs). A
  game made to use every byte of its console maps less than it would there, and is refused memory at times: its log has
  `MapPhysicalMemory ... REFUSED` lines. Some games take that in their stride; one that doesn't ends there.
- **A fault leaves no place.** When the console closes a port for a fault, it hands the program nothing: `crash.txt` has the
  kind of fault, from the console's own record, and the log up to it, but not where it happened. A report made with the
  detailed log on (*Advanced options*) says much more.
- Only a Switch 2 game on a Switch 2. A Switch game doesn't run on a Switch 2 through this tool.

## License

[MIT](LICENSE). The software is provided "as is", without warranty of any kind.
