# kodi-repo

Repozitár Kodi doplnkov BigTime (`bigtime-cargo/kodi-repo`, verejný). Kodi ho číta z GitHub Pages: priečinok `docs/` na vetve `master`, adresa `https://bigtime-cargo.github.io/kodi-repo/`. Čo je v `docs/` (zipy, `addons.xml`, `addons.xml.md5`, `index.html`, `privacy.html`), je zverejnené.

## Build
`./build.sh` zabalí každý doplnok zo `SOURCES` do `docs/<id>/<id>-<verzia>.zip`, skopíruje jeho `addon.xml` a vygeneruje `docs/addons.xml` + `.md5`. Zdroje:
- v tomto repe: `repository.bigtime`, `service.sc.keepalive`, `service.bigtime.setup`, `service.bigtime.streamlet`
- mimo neho (vlastné git repozitáre): `~/plugin.video.o2tv`, `~/plugin.video.magiogo`, `~/sosac-tuf/plugin.video.sosac.tuf`

## Vydanie
- Pri každej zmene doplnku zvýšiť verziu v jeho `addon.xml`, inak zariadenia zmenu nedostanú.
- Commitovať len cesty zmeneného doplnku (jeho priečinok, `docs/<id>/`, `docs/addons.xml(.md5)`, prípadne `build.sh`). Build prepíše aj zipy ostatných doplnkov (líšia sa len metadáta zipu), tie nechať necommitnuté.

## Detaily doplnkov
- `service.bigtime.setup/CLAUDE.md` (spoločný zoznam kanálov, záplaty, migrácia zariadení)
- `service.bigtime.streamlet/CLAUDE.md`
- `service.sc.keepalive`: popis v `~/kontrola-TCL/pamat/kodi-vseobecne/sc-keepalive-doplnok.md`
- O2 TV, Magio GO, Sosac: `CLAUDE.md` v ich repozitároch (`~/plugin.video.o2tv`, `~/plugin.video.magiogo`, `~/sosac-tuf`)

## Zrušené
- `service.bigtime.nba` (NBA a americký šport) je od 21. 11. 2026 zrušený: zdroje aj zipy sú zmazané z repozitára, zo zariadení ho odstraňuje `service.bigtime.setup` od 1.4.0 (`nba_cleanup_cycle`, pozri jeho CLAUDE.md). Nevracať do `build.sh`.
