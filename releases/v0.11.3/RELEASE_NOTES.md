# LIFEminer 0.11.3 — faster NEB sample tables, and Pearl on Windows

## All five algorithms on every platform

Windows now carries Pearl too. Earlier Windows builds accepted `-a pearl` and then told you to use the
Linux or HiveOS package; that gap is closed, so Quantus, Pearl, NEB, Monero and Zecnero all run from
every download.

## NEB builds its sample tables about twice as fast

Each new block's model needs its sample tables rebuilt on the CPU, and the GPUs wait while it happens.
That work is now vectorised, and the miner picks the widest instruction set the processor actually has:

| Path | Speedup over the old scalar code |
|---|---|
| AVX-512 | 2.4x |
| AVX2 | 1.9x |
| SSE4.1 | 1.7x |
| none of those | unchanged |

Every path produces byte-identical sample tables — verified against the untouched Apache-2.0 reference
over all 13,404 real samples of slot 0, plus five random models, and the row hashes are unchanged.

Measured on a six-GPU rig with an Intel Celeron G3930 (SSE4.1, no AVX2): the per-block pause dropped
from about 3.2 s to about 1.4 s. The gain shows in the average hashrate over several blocks, not in a
single speed line, because those are sampled between pauses anyway.

The miner reports the processor and the path it chose:

```
NEB: sample tables on Intel(R) Celeron(R) CPU G3930 @ 2.90GHz, SSE4.1
NEB: built the sample table for slot 0 (13404 rows of 3556 B, 48 MB) in 0.9 s [SSE4.1]
```

`LM_NEB_SIMD=scalar|sse|avx2` forces a narrower path, so you can compare them on one machine with one
binary. It can only lower what the CPU reports, never claim an instruction set the processor lacks.

```
LM_NEB_SIMD=scalar ./lifeminer -a neb --neb-rowtest     # the old path
./lifeminer -a neb --neb-rowtest                        # whatever this CPU has
```

On a few desktop parts AVX-512 downclocks the core; `LM_NEB_SIMD=avx2` is the way out if that ever
costs more than it saves.

## Also

- The sample table for a LINEAR layer stores its factors, never the outer product, so that layer's
  gradient was being computed every sample and discarded. It is no longer computed.
- Rows for a slot are cached per slot and least-recently-used, holding this block's model, the previous
  one and the dev-fee job's.

## Downloads

| File | For |
|---|---|
| `lifeminer-0.11.3.tar.gz` | HiveOS custom miner |
| `lifeminer-0.11.3-linux-x64.tar.gz` | Linux |
| `lifeminer-0.11.3-windows-x64.zip` | Windows, portable |
| `LIFEminer-Setup-0.11.3.exe` | Windows installer |

NEB needs `neb-datasets.bin` next to the miner; HiveOS fetches it on first run.
