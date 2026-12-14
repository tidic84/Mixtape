# Composants tiers / Third-party components

| Composant | Rôle | Licence | Source |
|---|---|---|---|
| [mpv](https://mpv.io) (build Windows de [shinchiro](https://github.com/shinchiro/mpv-winbuild-cmake/releases), `bin/mpv.exe`) | lecture audio | GPL-2.0-or-later | https://github.com/mpv-player/mpv · scripts de build : https://github.com/shinchiro/mpv-winbuild-cmake |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) (`bin/yt-dlp.exe`) | recherche et flux YouTube | Unlicense | https://github.com/yt-dlp/yt-dlp |
| [Deno](https://deno.com) (`bin/deno.exe`) | moteur JavaScript utilisé par yt-dlp pour déchiffrer les flux YouTube | MIT | https://github.com/denoland/deno |
| [Google Sans Flex](https://github.com/googlefonts/googlesans-flex) (`assets/fonts/sans-*.ttf`) | police de l'interface | SIL OFL 1.1 — `assets/fonts/OFL-google-sans-flex.txt` | https://github.com/googlefonts/googlesans-flex |
| [Material Icons Round](https://github.com/google/material-design-icons) (`assets/fonts/MaterialIconsRound-Regular.otf`) | icônes | Apache 2.0 — `assets/fonts/LICENSE-material-icons.txt` | https://github.com/google/material-design-icons |
| [LRCLIB](https://lrclib.net) | paroles synchronisées (service web) | — | https://github.com/tranxuanthang/lrclib |

mpv, yt-dlp et Deno ne sont pas inclus dans le dépôt : seulement dans le zip des releases, tels que publiés par leurs auteurs.
mpv, yt-dlp and Deno are not part of this repository, only bundled unmodified in release archives.
