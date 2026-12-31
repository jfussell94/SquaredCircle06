# Licensing

This page explains in plain words which license covers what. It is a technical overview, not legal advice. The license texts themselves always come first.

## The short version

| What | License |
|---|---|
| The project's own code and texts | GNU GPL, version 3 ([LICENSE](../LICENSE)) |
| Code by other projects | Their own licenses ([THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md), texts in [licenses/](../licenses)) |
| The original game: program, pictures, sound, names, logos | Not ours. Not covered, not included, never provided |

## Why GPL version 3

The port still contains parts of PS2Recomp, PCSX2, hctp-recomp and the Bink 2 decoder of Librempeg. They are under the GPL, so a program built with them has to be under the GPL as well. Another license for the project's own code can only be considered once those parts are gone.

## Three kinds of code

1. **The project's own code**: written for this port. It can be published.
2. **Code by others**: published only with its license and credit.
3. **Code made from the disc**: the parts of the game that have not been rewritten yet run as code converted from the original program. That is still the original game in another form. **It will not be published, neither as source nor inside a program.**

## What this means for a release

The GPL asks that a program is handed out together with its full source. Code made from the disc can not be handed out. A ready-made game program that holds both can therefore not be released.

The plan is that a release holds only code that may be shared, together with a converter. On first start, the converter reads the player's own disc and builds the game part on the player's PC. As more of the game is rewritten, less has to be converted.

## Never in this repository

- Disc images, game files, or anything taken out of them, including pictures, sound, films and text
- Code converted from the game
- Pictures or recordings of the game
- Private keys and passwords

The [.gitignore](../.gitignore) refuses everything that is not listed by name.
