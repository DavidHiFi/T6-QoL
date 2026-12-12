# Contributing to Quality Of Life

Thanks for helping. Bug reports, ideas and pull requests are all welcome. Most testing happens in the game, and the full rules for people and AI agents are in [AGENTS.md](AGENTS.md).

## Reporting a bug

Open an issue with the **Bug report** form and include:

- the mod version from the Mods menu, the map and mode, and solo or co-op
- the settings you changed and the steps that make it happen
- for a crash, the lines around the error in `%LOCALAPPDATA%\Plutonium\storage\t6\main\console_zm.log`

Take your Windows user name, folder paths, IP addresses and other players' names out first.

## Suggesting a feature

Open an issue that says what you want and why. Comment on an issue before you start work so only one person takes it.

## Sending a pull request

1. Fork the repo and create a branch from `main` (`fix/`, `feature/`, `docs/` or `chore/`).
2. You need Windows, PowerShell and Python 3. `build.bat offline` builds and runs the checks, and `build.bat` also installs it.
3. A fresh clone needs `mod.ff`, `mod.all.sabl` and `mod.all.sabs`: run `build_ff.bat` or copy them from the matching release zip.
4. Keep each pull request to one change, keep `.bat` files CRLF, and fill in the template.
5. Say what you tested: built, loaded (a map started with no script errors) and played. Write "not tested" for anything you skipped.

Agents are welcome. Say which one did the work, and check what it sends. Changes to the shared hub files need a word on the issue first ([AGENTS.md](AGENTS.md#how-a-change-reaches-main)).

## License

By contributing, you agree that your work is released under this repo's [MIT License](LICENSE). Work from someone else needs their permission or a compatible license, and a row in the README credits.
