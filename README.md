# Adventure Time — an Omarchy theme

A dark theme for [Omarchy](https://omarchy.org/) based on the
[Gogh](https://gogh-co.github.io/Gogh/) *Adventure Time* palette: Ooo's indigo
night sky, warm cream, Jake-yellow accents, Bubblegum coral, grass green and
Ice Kingdom cyan.

![Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/floatingskies/omarchy-adventure-time-theme
omarchy theme set "Adventure Time"
```

To update later:

```bash
omarchy theme update
```

## Palette

| Role | Color | |
| --- | --- | --- |
| Background | `#1F1D45` | Gogh night indigo |
| Foreground | `#F8DCC0` | Gogh cream |
| Accent | `#EFC11A` | Gogh cursor yellow |
| Blue | `#4E7CBF` | Gogh bright blue |
| Yellow | `#EFC11A` | Jake |
| Green | `#9EFF6E` | Grass Lands |
| Cyan | `#70A598` | Ice Kingdom |
| Magenta | `#A98BDD` | Marceline |
| Orange | `#E7741E` | Fire Kingdom |
| Red | `#FC5F5A` | Bubblegum coral |
| Brown | `#AC6A61` | Tree Trunks |

The hues are Gogh's; blue, magenta and brown are lifted slightly so they stay
readable on the indigo background. `colors.toml` carries every key Omarchy
expects — terminals, Neovim, VS Code, btop, the shell, the boot splash and the
rest are generated from it.

## Backgrounds

| | |
| --- | --- |
| `1-the-maze.jpg` | Finn and Jake in a dark maze |
| `2-flame-princess.jpg` | Flame Princess on flat orange |
| `3-ice-king.jpg` | Ice King on flat indigo |
| `4-land-of-ooo.jpg` | The whole cast of Ooo in one frame |

Cycle them with `omarchy theme bg next`, or pick one in the background switcher.

## Wallpaper credits

The wallpapers are *Adventure Time* art from
[Wallhaven](https://wallhaven.cc): `13mm51`, `4vpmqm`, `0pjy63`, `rdkeoq`.
*Adventure Time* and its characters are © Cartoon Network. The wallpapers are
included for personal use with this theme, are not covered by the MIT license,
and remain the property of their respective rights holders. If you own one of
these images and want it removed, please open an issue.

## License

The theme itself — `colors.toml`, this README and the preview — is released
under the MIT license. See [LICENSE](LICENSE). The wallpapers are excluded
(see above).
