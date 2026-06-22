# Fork notes — `ConfidentlyIncorrect/AIOStreams`

This is a customized fork of [Viren070/AIOStreams](https://github.com/Viren070/AIOStreams). Releases are built from the **`custom`** branch. Everything in [README.md](README.md) is upstream's documentation; this file covers only what's different and how it fits the wider stack.

## What's changed

**Native Cinemeta `#DUPE#` resolution** (`packages/core/src/metadata/service.ts`, `packages/core/src/db/schemas.ts`).

Cinemeta de-duplicates shows that have multiple regional IMDb entries (e.g. *Mayday* / *Air Crash Investigation* / *Air Disasters*, `tt2091498`) by renaming the duplicate's `name` to the literal `#DUPE#` and its slug to `<type>/dupe-<id>` — while still carrying the correct `tvdb_id`. The dupe's own IMDb id is dead at IMDb/TMDB, so stock AIOStreams falls back to the literal `#DUPE#` and every search runs as `dupe S01E10` → garbage results.

The patch: when the Cinemeta entry is a `#DUPE#` marker, resolve the real title from **TheTVDB** via the `tvdb_id` the entry still carries (instead of seeding `#DUPE#` as a title). So `tt2091498:4:6` now searches `air disasters S04E06`. Adds `slug` + `tvdb_id` to `MetaSchema` so the resolver can read them.

**Requires** the `TVDB_API_KEY` env var (Core → Metadata) — that's what TheTVDB resolution uses.

The diff is intentionally tiny and isolated to keep upstream merges trivial.

## Build & deploy (self-hosted Docker)

```bash
# on the host
git clone -b custom https://github.com/ConfidentlyIncorrect/AIOStreams aiostreams-src
cd aiostreams-src && docker build -t aiostreams:custom .
# point your compose at image: aiostreams:custom, set TVDB_API_KEY, then:
docker compose up -d
```

After merging upstream into `custom`, rebuild with the same `git pull && docker build && docker compose up -d`.

## Upstream sync

```bash
git remote add upstream https://github.com/Viren070/AIOStreams.git   # one-time
git fetch upstream && git switch custom && git merge upstream/main    # resolve, then rebuild
```

The patch touches two files in `packages/core/src/metadata` + `db/schemas.ts`, so conflicts are rare and small. Consider PR-ing the fix upstream — if accepted, drop the fork and run the official image.

## Ecosystem

Part of a self-hosted media stack feeding a single Android TV client:

| Project | Role |
| --- | --- |
| **[NuvioTV](https://github.com/ConfidentlyIncorrect/NuvioTV/tree/custom)** | Android TV client. Reconstructs `#DUPE#` titles client-side for display (the complement to this fork's search-side fix), plus scope search, a live EPG panel, and player fixes. |
| **AIOStreams** *(this repo, `custom`)* | On-demand stream aggregator — torrents (Torrentio/Comet) + a self-hosted Prowlarr → NZBGeek usenet pipeline, all resolved through TorBox. |
| **[usa-tv-next](https://github.com/ConfidentlyIncorrect/usa-tv-next)** | Live US TV addon (~293 channels, merged multi-source EPG, DaddyLive redundancy). |
| **[Comet (fork)](https://github.com/ConfidentlyIncorrect/comet/tree/tvdb-dupe-fix)** | Torrent-scraper addon (currently paused). |

Supporting infra: **Prowlarr + NZBGeek** (shared search), **TorBox** (debrid + usenet download), all behind **Caddy** on a single VPS.
