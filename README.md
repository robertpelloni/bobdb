# bobdb

**bobdb — the databases / storage engines category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/sqlite | sqlite/sqlite | 1a469a8339b26d33633624d6fe40dc7d151fe69b |
| libs/postgres | postgres/postgres | f4b9d6ebb18afa3841d364b06071c5ba7f615c04 |
| libs/rocksdb | facebook/rocksdb | 5152183df93bbff80ebde7840a405573ff36a20c |
| libs/leveldb | google/leveldb | 29465588d3dfdc80fba5e198037582b8fdb5dd60 |
| libs/duckdb | duckdb/duckdb | 7a68f047540d2ffe0d48695daedbecb4da108a69 |
| libs/lmdb | LMDB/lmdb | ba47717cc87753f86f24135c17bfaaa82d5daf53 |

SQLite is pinned from its GitHub mirror (sqlite/sqlite) of the canonical Fossil repo at sqlite.org.
