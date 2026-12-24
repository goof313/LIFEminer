# LIFEminer 0.11.8 — NEB tunes itself, and the log tells you what the card was doing

All five algorithms in every package: Quantus, Pearl, NEB, Monero and Zecnero, on Windows, Linux and HiveOS.

## Attempts per launch, measured on your card instead of guessed

How many attempts a launch should cover trades the cost of launching against how much of the sample table
is read at once, and the best answer differs between cards. NEB now measures it: right after the selftest,
while the models are already on the card, each candidate from 4,096 to 65,536 gets 1.5 s of warm-up and
2.5 s of timing, and the fastest is kept.

```
GPU1:   4096 attempts per launch -> 412.33 kH/s
GPU1:  65536 attempts per launch -> 578.14 kH/s
GPU1: using 65536 attempts per launch (578.14 kH/s)
```

The result is saved to `lifeminer-neb-tune.txt` beside the miner, so it costs about 20 seconds once, not
on every start. `--neb-tune` measures again, `--no-neb-tune` keeps the defaults, and setting `--neb-batch`
or `--neb-launch` yourself turns it off.

The warm-up matters more than it sounds. A card whose memory has dropped to its idle clock benchmarks
several times slower than the same card under load, which is enough to make a hand-run benchmark
meaningless. Measuring only after the clocks have risen is the difference between a number you can act on
and one that sends you chasing a problem that was never there.

## The log now says what the clocks were

Each card reports its core and memory clock, and its power draw where the driver offers it:

```
GPU1: 2040 MHz core, 7000 MHz memory, 90 W
GPU1: NVIDIA CMP 30HX  sm_75  bus 02  (26000 weights, ...)
```

Read through NVML, best-effort: if it is unavailable the miner simply says nothing about clocks. Worth
knowing if you share an overclocking profile between algorithms — a memory clock that suits one can cost
a great deal on another, and until now a log gave no way to tell.

## Everything from 0.11.6

NEB's sample tables are built by the GPU that will use them, one block per sample, so they never cross the
bus and the host CPU leaves the hot path. On a six-GPU rig with a Celeron G3930 the per-block pause fell
from about 1.8 s to about 0.2 s. The rows are byte-identical to the C reference's, checked byte for byte
before release and checked again on every start by the GPU selftest.

## Downloads

| File | For |
|---|---|
| `lifeminer-0.11.8.tar.gz` | HiveOS custom miner |
| `lifeminer-0.11.8-linux-x64.tar.gz` | Linux |
| `lifeminer-0.11.8-windows-x64.zip` | Windows, portable |
| `LIFEminer-Setup-0.11.8.exe` | Windows installer |

NEB needs `neb-datasets.bin` next to the miner; HiveOS fetches it on first run.

## Known gaps

- The Windows build of Pearl links and is checked, but has not been run on a Windows machine with an
  NVIDIA card.
- The AVX-512 host-table path has been verified on one Xeon only. `LM_NEB_SIMD=avx2` is the way out if
  AVX-512 downclocks your core more than it gains.
