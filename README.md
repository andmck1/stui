# stui

A tiny terminal launcher for your Steam games. One Python file, standard library only.

It reads the local Steam library (`libraryfolders.vdf` + `appmanifest_*.acf`)
and playtime / last-played from `userdata/*/config/localconfig.vdf`. With a
Steam Web API key it also lists the games you own but haven't installed.
Installed games launch with `steam://rungameid/<appid>`, and uninstalled ones
open Steam's install dialog with `steam://install/<appid>`. Either way Steam
does the real work, so DRM, Proton, cloud saves and the overlay behave as normal.

## Usage

```sh
stui                 # interactive picker
stui hades           # launch (or install) the best match directly
stui -l              # list the library (● installed, ◐ downloading)
stui -l -s playtime  # ...sorted by playtime (recent | name | playtime | size)
stui -i / -u         # only installed / only uninstalled
stui -r              # re-fetch owned games now
stui -a              # include Proton / Steam runtimes / other tools
stui -n              # dry run: print instead of launching/installing
stui -B              # hide the wordmark (or STUI_NO_BANNER=1)
```

| Key | Action |
| --- | --- |
| type | fuzzy filter |
| `↑` `↓` / `Ctrl-N` `Ctrl-P` | move |
| `PgUp` `PgDn` `Home` `End` | jump |
| `Enter` | play if installed, otherwise open Steam's install dialog (stui stays open to show progress) |
| `Tab` / `Shift-Tab` | cycle sort |
| `Ctrl-T` | cycle view: all / installed / not installed |
| `Ctrl-R` | re-sync owned games |
| `Ctrl-U` / `Ctrl-W` | clear filter / delete word |
| `Esc` | clear filter, or quit if empty |

Uninstalled games are dimmed and installed ones have a `●`.

## Install progress

Press Enter on an uninstalled game and stui opens Steam's install dialog. stui
stays open while you confirm the install there, then shows a progress bar on
that row until the game is ready to play:

```
 ◐ Hollow Knight      downloading ███████░░░░░░░░░  40%   5.6G/14.0G   18.2M/s
```

Steam only rewrites a game's `appmanifest_<id>.acf` byte counts at the start,
on pause and when it finishes. So stui measures the live size of
`steamapps/downloading/<id>/`, where Steam assembles the game files, against
the manifest's `BytesToStage`. This runs on a background thread and slows down
if the folder is slow to measure. `StateFlags` say whether a game is busy, so
installs and updates started from Steam itself show up too, along with paused
and queued downloads. If you close stui, the download carries on in Steam.

## Uninstalled games (Steam Web API key)

Steam only keeps installed games on disk, so the full owned list comes from the
official [`GetOwnedGames`](https://partner.steamgames.com/doc/webapi/IPlayerService#GetOwnedGames) API.

1. Get a key at <https://steamcommunity.com/dev/apikey> (any domain name works).
2. `stui --set-key YOUR_KEY` saves it to `~/.config/stui/api_key` (mode 600) and does a first sync.
   `$STEAM_API_KEY` also works.

The owned list is cached in `~/.cache/stui/` so the picker opens instantly. If
the cache is over an hour old, it refreshes in the background and the list
updates in place. Your SteamID is taken from the most recent login in
`config/loginusers.vdf`; set `$STEAM_ID` to override it. If the API returns no
games, set *Game details* to Public under your Steam profile's privacy settings.

Without a key, stui works as before and shows only installed games.

## Install

```sh
git clone https://github.com/andmck1/stui ~/dev/stui
ln -s ~/dev/stui/stui ~/.local/bin/stui
```

The Steam install is auto-detected (`~/.steam/steam`, `~/.local/share/Steam`,
Flatpak). Override it with `--steam-root` or `$STEAM_ROOT`.
