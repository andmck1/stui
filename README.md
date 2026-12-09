# stui

A tiny terminal launcher for your installed Steam games. One Python file, standard library only.

It reads the local Steam library (`libraryfolders.vdf` + `appmanifest_*.acf`),
pulls playtime and last-played from `userdata/*/config/localconfig.vdf`, and
launches games through Steam with `steam steam://rungameid/<appid>`, so DRM,
Proton, cloud saves and the overlay all work as normal.

## Usage

```sh
stui                 # interactive picker
stui hades           # launch the best match directly
stui -l              # list installed games
stui -l -s playtime  # ...sorted by playtime (recent | name | playtime | size)
stui -a              # include Proton / Steam runtimes / other tools
stui -n              # dry run: print instead of launching
```

| Key | Action |
| --- | --- |
| type | fuzzy filter |
| `↑` `↓` / `Ctrl-N` `Ctrl-P` | move |
| `PgUp` `PgDn` `Home` `End` | jump |
| `Enter` | launch and exit |
| `Tab` / `Shift-Tab` | cycle sort |
| `Ctrl-U` / `Ctrl-W` | clear filter / delete word |
| `Esc` | clear filter, or quit if empty |

The Steam install is auto-detected (`~/.steam/steam`, `~/.local/share/Steam`,
Flatpak). Override with `--steam-root` or `$STEAM_ROOT`.

## Install

```sh
git clone https://github.com/andmck1/stui ~/dev/stui
ln -s ~/dev/stui/stui ~/.local/bin/stui
```

Only installed games are listed. Steam doesn't keep your full owned library on
disk, so listing uninstalled games would need the Steam Web API.
