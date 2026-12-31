# Third-party notices

The port stands on the work of others. Thank you to all of them.

This list describes the development build of 30 December 2026. The source code is not in this repository yet, so none of the code below is either. Only the license texts are, in [licenses/](licenses). If a credit is wrong or missing, please open an issue.

## In the game program

| Part | By | Used for | License |
|---|---|---|---|
| [PS2Recomp](https://github.com/ran-j/PS2Recomp) | ran-j and contributors | Base of the port: memory, threads, timers, emulated sound processor | [GPL-3.0](LICENSE) |
| [PCSX2](https://github.com/PCSX2/pcsx2) | PCSX2 Dev Team. Parts based on mpeg2dec by Michel Lespinasse and Aaron Holtzman | Old film decoder. The project's own decoder does the work now, this one is still in the build | [GPL-3.0 or later](LICENSE), parts GPL-2.0 or later |
| [hctp-recomp](https://github.com/BigDaddyJRich/hctp-recomp) | [BigDaddyJRich](https://github.com/BigDaddyJRich) and contributors | A shortcut for drawing characters, the design of the worker thread for drawing lists, and smaller fixes, all changed for this port | [GPL-3.0](LICENSE) |
| [Librempeg](https://github.com/librempeg/librempeg) | Konstantin Shishkov (2014), Paul B Mahol (2019) | Bink 2 decoder for entrance films of newer games, changed for this port | [GPL-3.0 or later](LICENSE) |
| [FFmpeg](https://ffmpeg.org) | FFmpeg developers | Music and films from the player's own files | LGPL-2.1 or later, or GPL, depending on the build. Will be stated exactly with the first release |
| [ww2ogg](https://github.com/hcs64/ww2ogg) | Adam Gashlin, Xiph.org Foundation | Tables for reading songs of Xbox 360 games | [BSD-3-Clause](licenses/ww2ogg.txt) |
| [Atkinson Hyperlegible](https://github.com/googlefonts/atkinson-hyperlegible) | Braille Institute of America | Font of the settings menu | [SIL OFL 1.1](licenses/Atkinson-Hyperlegible.txt) |

## In the launcher

| Part | By | Used for | License |
|---|---|---|---|
| [Preact](https://github.com/preactjs/preact) | Jason Miller | The launcher's pages | [MIT](licenses/Preact.txt) |
| [htm](https://github.com/developit/htm) 3.1.1 | Jason Miller | The launcher's pages | [Apache-2.0](licenses/htm.txt) |
| [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) 1.0.4314.35 | Microsoft | Shows the pages in a Windows window | [BSD-style](licenses/WebView2.txt) |
| [Barlow](https://github.com/jpt/barlow) | The Barlow Project Authors | Font | [SIL OFL 1.1](licenses/Barlow.txt) |
| [Black Ops One](https://github.com/SorkinType/Black-Ops) | Sorkin Type | Font of the headings | [SIL OFL 1.1](licenses/Black-Ops-One.txt) |
| ww2ogg | see above | Tables for reading songs of Xbox 360 games | [BSD-3-Clause](licenses/ww2ogg.txt) |

## Used earlier, no longer in the program

Most of these went out on 29 December 2026, when the port got its own Direct3D 11 renderer, window, controller and sound code:

- [paraLLEl-GS](https://github.com/Arntzen-Software/parallel-gs) (LGPL-3.0 or later) and [Granite](https://github.com/Themaister/Granite) (MIT) by Hans-Kristian Arntzen, with volk by Arseny Kapoulkine and stb by Sean Barrett
- The Direct3D 11 renderer of [WWE Crush Hour PC](https://github.com/KaikoClanworth1/wwe-crush-hour-pc) by KaikoClanworth1 (GPL-3.0), which came to the port through hctp-recomp
- [raylib](https://github.com/raysan5/raylib) by Ramon Santamaria and [GLFW](https://github.com/glfw/glfw) by Marcus Geelnard and Camilla Löwy (both zlib)
- [xxHash](https://github.com/Cyan4973/xxHash) by Yann Collet (BSD-2-Clause)
- [Montserrat](https://github.com/JulietaUla/Montserrat) by The Montserrat Project Authors (SIL OFL 1.1), the first font of the settings menu

## Knowledge and tools

No code of these is in the program:

- The HCTP PC project (J-RichTalks!): names and research on functions of SvR 2006
- PCSX2: how the console's graphics and sound behave
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) (Apache-2.0) and its Emotion Engine extension: reading the original program

## The original game

*WWE SmackDown! vs. Raw 2006* was developed by Yuke's and published by THQ. The game, its contents and all names and logos belong to their owners. Nothing of it is included here.
