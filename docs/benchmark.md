# Benchmark

To run the benchmark yourself:

```bash
git clone https://github.com/WiseLibs/better-sqlite3.git
cd better-sqlite3
npm install
npm run build-release
node benchmark
```

The built-in [`node:sqlite`](https://nodejs.org/api/sqlite.html) module is included automatically when the running Node.js version provides it.

# Results

These results are from 12/02/2026, on a MacBook Air (M2, 2022, macOS 27.2.1), using nodejs v26.13.1. better-sqlite3 and node:sqlite both used SQLite 3.54.1; node-sqlite3 used its bundled SQLite 3.44.2.

```
--- reading rows individually ---
better-sqlite3 x 613,077 ops/sec ±0.09%
node-sqlite3   x 44,833 ops/sec ±0.32%
node:sqlite    x 585,606 ops/sec ±0.08%

--- reading 100 rows into an array ---
better-sqlite3 x 59,109 ops/sec ±0.09%
node-sqlite3   x 8,056 ops/sec ±0.13%
node:sqlite    x 33,596 ops/sec ±0.12%

--- iterating over 100 rows ---
better-sqlite3 x 28,079 ops/sec ±0.14%
node-sqlite3   x 451 ops/sec ±0.37%
node:sqlite    x 20,899 ops/sec ±0.2%

--- inserting rows individually ---
better-sqlite3 x 110,503 ops/sec ±1.91%
node-sqlite3   x 32,528 ops/sec ±0.98%
node:sqlite    x 111,251 ops/sec ±1.54%

--- inserting 100 rows in a single transaction ---
better-sqlite3 x 7,583 ops/sec ±1.52%
node-sqlite3   x 493 ops/sec ±0.46%
node:sqlite    x 7,446 ops/sec ±1.53%
```

> All benchmarks are executed in [WAL mode](./performance.md).
