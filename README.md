# Sepia for VS Code

**A warm, paper-like light theme with vivid, clearly distinguishable syntax colors.**

Low blue light, cream background, and a gruvbox-rooted palette — gentle on the eyes
during long sessions, without sacrificing syntax readability.

A faithful VS Code port of [Adam Wojszczyk's Sepia theme](https://plugins.jetbrains.com/plugin/16118-sepia-theme)
for JetBrains IDEs (MIT). If you loved it in PyCharm, this is the same feeling in VS Code.

![Sepia for VS Code — Python preview](https://raw.githubusercontent.com/Weevil-Breeder/sepia-for-vscode/main/preview.png)

## Why sepia?

*Sepia* is literally the ink of the cuttlefish — hence the little fella in the icon,
drawn by the original theme author. The palette keeps blue light low and contrast
calm, while syntax roles stay vividly separated: you can tell a parameter from a
field from a keyword at a glance.

## Palette

| Swatch | Hex | Role |
|:---:|---|---|
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-f9f5d7?style=flat-square) | `#f9f5d7` | Editor background — warm cream |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-282828?style=flat-square) | `#282828` | Text, function & class names |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-458588?style=flat-square) | `#458588` | Keywords, numbers, `self` — bold teal |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-689d6a?style=flat-square) | `#689d6a` | Strings — bold green |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-b16286?style=flat-square) | `#b16286` | Variables & parameters — magenta |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-8f3f71?style=flat-square) | `#8f3f71` | Object fields, dunders — deep purple |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-98971a?style=flat-square) | `#98971a` | Decorators — olive |
| ![](https://img.shields.io/badge/%20%20%20%20%20%20-928374?style=flat-square) | `#928374` | Comments & docstrings — gray italic |

## Highlights

- 🎨 Full workbench theming — sidebar, tabs, status bar, menus, quick pick
- 🐍 Python-aware token colors — decorators, `self`/`cls`, keyword arguments, dunder methods
- 📓 Notebook-friendly — cell backgrounds and outputs styled to match
- 🖥️ Terminal — complete gruvbox-light ANSI palette
- 🔍 Diff, search, and error colors tuned to the same palette

## Install

1. Search **"Sepia for VS Code"** in the Extensions view, or:

   ```
   code --install-extension hedinhong007.sepia-for-vscode
   ```

2. Press `Ctrl+K Ctrl+T` and pick **Sepia (PyCharm)**.

## Credits & License

- Original theme & cuttlefish logo: [Adam Wojszczyk — Sepia Theme](https://gitlab.com/adam.wojszczyk.public/sepia-theme) (MIT)
- Palette roots: [gruvbox](https://github.com/morhetz/gruvbox) light
- MIT licensed — see LICENSE for full attribution
