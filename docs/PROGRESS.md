# Progress

State of 31 December 2026. "In use" means it runs in the current build and was played with. Nothing here is released yet.

## The game's own code

About **14.4 %** of the main program is written fresh by hand (303,344 of 2,104,384 bytes, 1,538 functions). Counting the parts the game loads later, such as the menus, it is about 4.5 %. Everything else still runs as code converted from the disc. Each new part is compared with the original before it takes over.

| System | State | Left to do |
|---|---|---|
| Object memory, text, crowd, frame values | Done | |
| Roster | Done | |
| Results of matches nobody plays | Done | |
| Files: finding, reading, unpacking | Done | |
| Match setup and rules | Done | |
| Profile and saves | Done | More testing of saving and loading |
| Animation and skeleton | Nearly done | The figures themselves (bones and skin) |
| Menus | Part done | The menus themselves, about 3,000 functions |
| Wrestlers in the ring | Part done | Starting moves and holds, hits, reversals, stamina, damage |
| Ring, ropes, weapons, cages, referee, managers | Started | Weapons in the hand are in use. The ropes are written, but not built yet |
| Season and GM mode | Not started | Calendar, story, booking |
| Computer opponents | Not started | |
| Camera, entrances, scenes | Not started | |
| Create modes | Not started | |

## Around the game

| Part | State | Note |
|---|---|---|
| Picture (Direct3D 11) | In use | Own renderer. Vulkan is no longer used. Not tested on NVIDIA and Intel cards yet |
| Window, controllers, sound output | In use | Own code. Tested with one real Xbox controller |
| Sound effects, voices, commentary, crowd | In use | Own players. The emulated sound processor still starts with the game |
| Films of the disc | In use | Own decoder. PCSX2's decoder is still in the build |
| Save files | In use | Own format instead of a memory card |
| Music and entrance films of other games | In use | Own players on top of FFmpeg |
| Threads and timers | Not started | Still PS2Recomp's runtime |
| 64-bit memory | Barely begun | The game still lives in one 128 MB block |
| A release anyone can download | Last | See [LICENSING.md](LICENSING.md) |

## Launcher

19 of 35 items are done, 11 are partly done and 5 are not done.

| Area | Done | Still open |
|---|---|---|
| Basics | Settings, cheats, mods, logs, restore points, tutorials, roster table, search, game check | Building the game from the launcher is not fully tested |
| Shows | A page for every big show, match cards, starting a match from a card, theme song player | Playing a whole night, full title histories |
| Museum | Entrances in 3D, champions with their belts, careers, moves | Loose shirts and robes |
| Create | Song cutter, photo booth | Superstars, arenas, entrances and entrance films work in the launcher but need testing in the game. Belt workshop not started |
| My game | Match maker | Importing characters, arenas and songs needs a full test |

Everything the launcher shows from the game is read from the player's own discs. Shared creations hold settings and names only, never game files.

## Next

1. The ropes, then starting a hold and what follows from it
2. The camera and the entrances
3. TV-style replays, as a switch that is off by default
