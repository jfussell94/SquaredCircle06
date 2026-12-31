# Progress

State of 31 December 2026, 09:40 (US Central). "In use" means it runs in the current build and was played with. Nothing here is released yet.

## The game's own code

About **22.8 %** of the main program is written fresh by hand (511,016 of 2,242,408 bytes, 2,281 functions). Counting the parts the game loads later, such as the menus, it is about 8.6 %. Everything else still runs as code converted from the disc. Each new part is compared with the original before it takes over. The first version of this page, early on 31 December, said 14.4 %; by the count used now that was 14.5 %.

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
| Wrestlers in the ring | Part done | Reversals, stamina, damage, and the match code the game loads later. New: starting holds, clothes and hair that move, who is hit by what, bruises and blood |
| Ring, ropes, weapons, cages, referee, managers | Part done | What weapons do, referee, managers. New: the ring, the ropes and how they swing, the parts of an arena |
| Season and GM mode | Not started | Calendar, story, booking |
| Computer opponents | Not started | |
| Camera, entrances, scenes | Part done | The camera of the match, shadows. New: recorded cameras, lights, effects such as water and sparks, camera flashes in the crowd |
| Create modes | Started | Superstar, moves, entrance, stable. New: making a championship belt (parts, prices, the belt itself, its first pages) |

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

1. The other pages of Create A Championship
2. The camera of the match, then reversals, stamina and damage
3. TV-style replays, as a switch that is off by default
