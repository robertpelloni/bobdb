# bobdb

**BDK category library — databases / storage engines.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Embedded and server storage engines and databases. SQLite is pinned from the GitHub mirror of its Fossil canonical home.

## Reference submodules (6)

| Path | Source | Pin |
|---|---|---|
| libs/duckdb | https://github.com/duckdb/duckdb.git | 7a68f047540d2ffe0d48695daedbecb4da108a69 |
| libs/leveldb | https://github.com/google/leveldb.git | 29465588d3dfdc80fba5e198037582b8fdb5dd60 |
| libs/lmdb | https://github.com/LMDB/lmdb.git | ba47717cc87753f86f24135c17bfaaa82d5daf53 |
| libs/postgres | https://github.com/postgres/postgres.git | f4b9d6ebb18afa3841d364b06071c5ba7f615c04 |
| libs/rocksdb | https://github.com/facebook/rocksdb.git | 5152183df93bbff80ebde7840a405573ff36a20c |
| libs/sqlite | https://github.com/sqlite/sqlite.git | 1a469a8339b26d33633624d6fe40dc7d151fe69b |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
