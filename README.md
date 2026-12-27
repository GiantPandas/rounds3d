# Rounds 3D

Isometric, card-building arena shooter for 2–8 browser players — elimination rounds, losers draft
cards (27-card pool with painted faces), first to N wins across 6 arenas; host picks arena,
rounds-to-win and offers per pick (`?level=`, `?wins=`, `?offers=`).

**This repo is the canonical home of Rounds 3D** — extracted from the studio repo
[GiantPandas/draum-net](https://github.com/GiantPandas/draum-net) on 2026-12-18; the studio repo
keeps a mirror of `games/rounds3d/` until the extraction is proven. The engine/studio source of
truth stays there — engine updates reach this repo by re-vendoring (`npm run vendor-engine`,
`npm run sync`).

## Run it

Node.js 20.19+ and nothing else — zero npm dependencies:

```bash
npm run play       # builds dist-site/ and serves it; open the printed URL, share the room code
npm run dev        # draum studio hot-dev for this game
```

## Gates

```bash
npm test                # protocol + feature unit tests
npm run check           # mp check + staleness gate
npm run test:e2e:rounds # the browser acceptance gate (headless three-tab run)
```

Play by hand:
The e2e gate runs through the in-tree engine — a fresh clone needs the one-time build sequence
(**skap builds BEFORE engine; `vendor-engine` is a ROOT script**; engine's tsc resolves
`skap/runtime`):

```bash
cd skap && npm install && npm run build
cd ../engine && npm install && npm run build
npm run vendor-engine   # repo root
npm run check           # ends `staleness: clean`
```

Until then the staleness gate skips with a warning (by design); `npm run play` and `npm test` need
no build at all — the engine runtime is vendored (`vendor/engine/`, pinned in its VERSION file).

Play by hand: `npm run dev`, open the printed URL, type a name, **Create room**, share the code.
The host tab IS the room — closing it ends the room; there is no migration.

Maintainers: `AGENTS.md` (multiplayer invariants) before changing anything; `Rounds2d.md` is the
design doc this game was built from; `docs/` carries the engine authoring guides.

