## LIFEminer v0.10.2: NEB on the per-sample table kernel

> **0.10.0 did not actually enable it.** An edit to the default silently matched nothing and that release still ran
> the old scan kernel - its log says `(scan kernel)`. 0.10.2 is the build that uses the table kernel; it now also
> prints `NEB: per-sample table kernel` at startup so the kernel in use cannot be mistaken.

### The big change: `--neb-kernel table` is the default
NEB ships two GPU kernels. Until now LIFEminer used the one that runs all sixteen samples of an attempt through the
network on the GPU - about 2.9 million multiply-adds per attempt. The table kernel works the other way round: the host
evaluates **each sample once per model** with the reference's `neb2_sample_grad` and uploads one row per sample, then
an attempt reads its sixteen rows, adds them, clips and hashes - roughly 26,000 adds. **About a hundred times less GPU
work per attempt**, for tickets that are identical bit for bit.

* **Verified before release, not on your rig.** The table kernel was run on the CPU against the C reference through
  LIFEminer's kernel harness: 256 attempts on slot 0 and both slots at 16, every digest identical, no out-of-bounds
  under AddressSanitizer. The row tables LIFEminer builds were then checked byte for byte against a separate
  sequential implementation - same BLAKE3 on both slots.
* **Cost on the host:** about 2 seconds per model for the Kepler slot and 1 second for TESS, parallel across cores,
  once per model change. Tables are built once and shared by every GPU in the rig.
* **Memory:** a row is 3,556 bytes, so the tables are 47.7 MB and 25.2 MB - trivial next to the 110 MB of scratch the
  other kernel needs.
* `--neb-kernel scan` goes back to the previous kernel, and `--neb-rowtest` prints the table hashes and exits.
* Every GPU still proves itself against the reference at startup, so a card where this kernel disagrees is refused
  rather than allowed to mine.

### Why
On a six-GPU rig the scan kernel faults with `an illegal memory access` within seconds to minutes, on all six cards at
once, while being exact over 6,000 attempts on the CPU under AddressSanitizer and matching the reference layout byte
for byte. SRBMiner's release notes point at the likely reason for the simultaneity: on NEB "the model and its weights
change how much work the GPU does, so hashrate and power draw can rise or fall from block to block, even at fixed
clocks." The table kernel draws far less, and is the path a competitive miner wants regardless.

### Everything else from the 0.9.x line
NEB mining itself - the pool protocols (`neb-pool/2` and `neb-pool/1`, LuckyPool's and pearlhash.io's dialects), the
dataset loading and BLAKE3 check, the combined two-slot ticket, the per-GPU startup selftest, the re-check of every
share against the reference before it is sent, the 0.9% dev fee, and Windows, Linux and HiveOS packages.

| `-a` value | Coin | Hardware | Dev fee |
|---|---|---|---|
| `quantus` (default) | Quantus (QTC) | NVIDIA GPU | 1.5 % |
| `pearl` | Pearl (PRL) | NVIDIA GPU | 0.9 % |
| `neb` | NEB (Neural Engine Byte) | NVIDIA GPU | 0.9 % |
| `rx/0` | Monero (XMR) | CPU | 0.9 % |
| `zecnero` | Zecnero (ZMR) | CPU | 0.9 % |

### Credits
NEB's reference implementation, CUDA kernels and specifications are Apache-2.0 from
[SilasEigen/neb](https://github.com/SilasEigen/neb), whose repository permits use in a closed-source miner.
See `NOTICE` in every package.
