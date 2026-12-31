# SquaredCircle06

Unofficial native PC port of the 2005 PlayStation 2 wrestling game *SvR 2006* (USA version, SLUS-21286).

**Status: work in progress. There is nothing to download yet, and the source code is not in this repository yet.** For now this page holds the documentation, the credits and the licenses.

## Goals

- Run the game as native PC code, with no emulation left at the end
- Keep the original game 1:1. Everything we add is an on/off switch, and with every switch off only the original behavior runs
- Full speed on common NVIDIA, AMD and Intel hardware
- Write down how the game works, so that others can make mods for it

## Where it stands

- The game starts, and its menus, entrances and matches run on the developer's PC at 60 frames per second
- About 22.8 % of the main program is rewritten by hand as normal C++. The rest still runs as code converted from the disc
- The picture (Direct3D 11), window, controllers, sound output, sound effects, disc films and save files run on the project's own code
- A launcher with settings, mods, wrestler and arena tools is in use on the developer's PC

Details: [docs/PROGRESS.md](docs/PROGRESS.md)

## What you will need

- Your own copy of the game disc (USA version)
- A 64-bit Windows PC with a Direct3D 11 graphics card. NVIDIA and Intel cards have not been tested yet
- For the launcher: Microsoft's WebView2, which is part of Windows 11

No game files are included here, and none will be provided. Please do not ask for them.

## Documentation

| Page | What is in it |
|---|---|
| [docs/PROGRESS.md](docs/PROGRESS.md) | What is done and what is not |
| [docs/LICENSING.md](docs/LICENSING.md) | Which license covers what, and what will never be published |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Everyone whose work the port uses or learned from |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to report a problem or help |

A building guide follows together with the source code.

## Who makes this

| Contributor | Part |
|---|---|
| [jfussell94](https://github.com/jfussell94) | Project lead, testing |
| [BigDaddyJRich](https://github.com/BigDaddyJRich) | Code and ideas from his port [hctp-recomp](https://github.com/BigDaddyJRich/hctp-recomp): character drawing, the worker thread for drawing lists, smaller fixes |
| Claude, an AI model made by Anthropic | Much of the code and of these texts |

It would not exist without [PS2Recomp](https://github.com/ran-j/PS2Recomp), PCSX2, FFmpeg and many others. All of them are named in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

GNU General Public License, version 3, see [LICENSE](LICENSE). This covers the project's own work only, not the original game. Parts by others keep their own licenses.

## Disclaimer

This is a fan project. It is not affiliated with or endorsed by WWE, THQ, Yuke's, 2K, Sony or Anthropic.
All trademarks belong to their owners.
