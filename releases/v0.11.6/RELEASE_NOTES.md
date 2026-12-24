# LIFEminer 0.11.6 — NEB sample tables built on the GPU

All five algorithms in every package: Quantus, Pearl, NEB, Monero and Zecnero, on Windows, Linux and HiveOS.

## The sample table now builds on the card

NEB's model changes with every block, and each new model needs a fresh table of per-sample gradients
before any attempt can run. Until now the host built it, and on a mining-board CPU that stalled every GPU
for a second or two per block. The table is now built by the GPU that will use it, one block per sample,
and never crosses the bus.

Measured on a six-GPU rig with a Celeron G3930:

| | 0.11.3 | 0.11.6 |
|---|---|---|
| slot 0 (13,404 rows, 48 MB) | 1.2–1.5 s | **0.1–0.2 s** |
| slot 1 (7,089 rows, 25 MB) | 0.6 s | **0.0–0.1 s** |

All six cards build at once rather than queueing behind the host, so the per-block pause fell from about
1.8 s to about 0.2 s. What remains of it is the pool round-trip for the new weights.

The rows are byte-identical to the ones the C reference produces — checked byte for byte against
`neb2_sample_grad` before release, and checked again on every start by the GPU selftest, which verifies
16 digests and 5 tickets per card against the official code using the table the GPU just built. A card
whose kernel fails to load, or errors, falls back to host-built tables with a warning instead of dying.
`--neb-rows-cpu` forces the host path in the same binary.

## Also in this release

- **NEB `--benchmark` works.** It previously demanded `-o` and `-u` and printed the usage text instead of
  running, so hashing without a pool was impossible for this algorithm whatever the help said. It now runs
  the no-pool throughput path and reports a rate per GPU.
- **Faster host-built tables**, for the fallback path and for CPUs without a GPU: the per-sample gradient
  is vectorised and the miner picks the widest instruction set the processor actually has — AVX-512 2.4x,
  AVX2 1.9x, SSE4.1 1.7x. Every path produces identical tables. The miner logs the processor and the path.
- `--neb-rows N` builds the table from only the first N dataset samples, so it fits in cache. It is a
  benchmark experiment for measuring what the table reads cost; its tickets do not match the chain, and
  the miner refuses to mine with it.

## Downloads

| File | For |
|---|---|
| `lifeminer-0.11.6.tar.gz` | HiveOS custom miner |
| `lifeminer-0.11.6-linux-x64.tar.gz` | Linux |
| `lifeminer-0.11.6-windows-x64.zip` | Windows, portable |
| `LIFEminer-Setup-0.11.6.exe` | Windows installer |

NEB needs `neb-datasets.bin` next to the miner; HiveOS fetches it on first run.

## Known gaps

- The Windows build of Pearl links and is checked, but has not been run on a Windows machine with an
  NVIDIA card. Please report anything odd.
- The AVX-512 table path has been verified on one Xeon only. On a few desktop parts AVX-512 downclocks the
  core; `LM_NEB_SIMD=avx2` is the way out if that costs you more than it saves.
