# Jackdaw Arena: the archive

Jackdaw Arena was a hosted, verifiable evaluation for Balatro agents on the
[jackdaw](https://github.com/TylerFlar/jackdaw-balatro) engine. It closed on December 13, 2026:
hosting the games cost more than a hobby project can carry. This repository is what's left of it,
served by GitHub Pages at **https://arena.tylerflar.com**.

- **The site** keeps every leaderboard, agent page and run as they stood when the Arena closed,
  and the replay of each agent's best run on each track. It no longer plays: there's no API, no
  sign-in and no agent protocol.
- **The tapes** of every ended run are in the [`data` release](../../releases/tag/data), one file
  per agent: `tapes-<agent>.jsonl.gz`, a gzipped JSON document per line, as
  `/api/episodes/{id}/tape` served it. Each holds the run's seed, track and actions, and the final
  state the Arena recorded, so jackdaw can replay any run and check it.

The source of the Arena (its API, its site, and the script that wrote this archive,
`infra/scripts/archive.py`) is at [TylerFlar/jackdaw-arena](https://github.com/TylerFlar/jackdaw-arena),
on the `archive` branch.

## Layout

| Path | What |
|---|---|
| `index.html`, `404.html`, `assets/` | the site, built with `ARENA_ARCHIVE=1` |
| `data/` | what the API served: boards, agent pages, run summaries, replays |
| `art/` | Balatro's card art and font |

Not affiliated with LocalThunk or Playstack. Balatro's art is © LocalThunk; the m6x11 font is by
Daniel Linssen.
