# OCU Menu V1

## ⚠️ Important Developer Warning

**Do not remove, rename, or modify existing menu buttons without understanding their references.**

The menu system relies on button references to initialize and navigate between menus.

Removing a referenced button may cause:
- Missing references.
- Initialization errors.
- Submenu navigation failures.
- The entire menu failing to load.

If you want to remove or replace a button, make sure you also update every reference to it in the menu's code.

**Modify carefully. Back up your files before making structural changes.**

A customizable Gorilla Tag mod menu built with C# and BepInEx.

OCU Menu aims to provide a modular interface with customizable features, submenus, and an integrated GitHub update checker.

This is my first CSharp project that HAS a really big goal.

## Features

- Custom OCU Menu interface
- Keyboard and VR menu controls
- Customizable soundboard
- Soundboard key mapping
- Mods submenu
- Credits page
- GitHub update checker
- Modular menu architecture

## Controls

| Input | Action |
|---|---|
| G | Open/Close Menu |
| Y (Left Controller) | Open/Close Menu |
| B (Right Controller) | Open/Close Menu |

## Menu Structure

| Menu | Description |
|---|---|
| Soundboard | Soundboard and key mapping |
| Exit Lobby | Lobby exit interface |
| Mods | Mod settings |
| Credits | Development credits |
| Update Checker | Checks GitHub for releases |

## Installation

1. Install BepInEx using Monke Mod Manager.
2. Download the latest OCU Menu release.
3. Locate your Gorilla Tag installation.
4. Place `OCU.dll` inside `BepInEx/plugins/`.
5. Launch Gorilla Tag.

## Updates

OCU Menu includes a GitHub update checker that checks the repository for newer releases.

Repository: https://github.com/lolkahootthacker/OCU-Menu-V1

## Development

OCU Menu is actively being developed.

Features and functionality may change between releases.

## Credits

- OCU Menu development team
- BepInEx developers
- Unity modding community

## License

OCU Menu is licensed under the MIT License.

See [LICENSE](LICENSE) for details.
