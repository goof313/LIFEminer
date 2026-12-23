## LIFEminer v0.10.4

Five coins from one binary, on Windows, Linux and HiveOS.

| `-a` value | Coin | Algorithm | Hardware | Dev fee |
|---|---|---|---|---|
| `quantus` (default) | Quantus (QTC) | QPoW (Poseidon2) | NVIDIA GPU | 1.5 % |
| `pearl` | Pearl (PRL) | pearlhash (NoisyGEMM) | NVIDIA GPU | 0.9 % |
| `neb` | NEB (Neural Engine Byte) | nebhash v2 | NVIDIA GPU | 0.9 % |
| `rx/0` | Monero (XMR) | RandomX | CPU | 0.9 % |
| `zecnero` | Zecnero (ZMR) | RandomX `rx/zecnero2` | CPU | 0.9 % |

Windows covers Quantus, NEB, Monero and Zecnero; Pearl runs on Linux and HiveOS.

### NEB: the per-sample table kernel
NEB's proof of work is unlike the others: every attempt is one deterministic integer **training step** of the neural
network the chain itself owns, over real Kepler and TESS exoplanet signals, and the ticket is the BLAKE3 of the
resulting gradient digests. All integer, so every rig agrees to the bit.

LIFEminer runs the faster of NEB's two kernels. Instead of putting all sixteen samples of an attempt through the
network on the GPU, the host evaluates **each sample once per model** and an attempt adds its sixteen rows, clips and
hashes - about a hundred times less GPU work, for tickets identical bit for bit.

**Measured on a six-GPU rig** (RTX A400 + four CMP 30HX + CMP 40HX), reported by HiveOS:

| | scan kernel | table kernel |
|---|---|---|
| RTX A400 | 1.38 kH/s | **220 kH/s** |
| CMP 30HX (each) | 3.25 kH/s | **570-579 kH/s** |
| CMP 40HX | 5.76 kH/s | **865 kH/s** |
| rig total | 20.15 kH/s | **3.38 MH/s** |

3.38 MH/s at 713 W is about 4.7 kH per watt, with the rig's CPU load average at 0.26 - the host is not in the way.

A table costs about 1.5 seconds of CPU per model change and is built once for the whole rig.
`--neb-kernel scan` selects the other kernel.

### 0.10.4: launch size matched to the kernel
The table kernel needs no scratch buffer and its natural launch is 65,536 attempts, but it had inherited the
64-attempt launch the scan kernel needs for its 216 KB-per-attempt scratch. That meant 128 launch-and-synchronise
round trips per iteration per GPU - a load average of 6 on a rig board whose job is to feed GPUs, with the cards
idling between launches. The table kernel now launches 65,536 at a time and allocates no scratch at all (saving
14 MB of VRAM per GPU as well). `--neb-launch N` and `--neb-batch N` still override, per kernel.

### How NEB is kept honest
- Every GPU is proved against the official NEB reference code before it is allowed to mine - digests and the
  combined-ticket comparison - and a card that disagrees is refused rather than used.
- Every share a GPU reports is re-checked with that same reference code before it is sent, so a bad share never
  reaches your pool.
- The 16 MB `neb-datasets.bin` is fetched automatically by the start scripts and the HiveOS runner, and its BLAKE3
  is verified on load.
- Both stratum dialects are handled: `neb-pool/2` with nineteen-field jobs and `mining.get_model`, and the
  `neb-pool/1` form where the pool pushes the weights and names them in `weights_hashes`. That includes model deltas
  and model reuse, weights as hex or base64 and packed or one byte per weight, and hex `time`/`nonce` in submits when
  a pool insists. Tested against pearlhash.io and LuckyPool.

### HiveOS flight sheet for NEB
| Field | Value |
|---|---|
| Miner name | `lifeminer` |
| Installation URL | `https://github.com/goof313/LIFEminer/raw/main/releases/v0.10.4/lifeminer-0.10.4.tar.gz` |
| Hash algorithm | `nebhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `neb.2miners.com:9494` |
| Pass | `x` |
| Extra config arguments | `-a neb` |

### Known issues
- **TLS is not supported** on any algorithm. Use a pool's plain TCP port.
- **Pearl is Linux and HiveOS only.**
- NEB's other kernel (`--neb-kernel scan`) faults with `an illegal memory access` on some rigs after seconds to
  minutes, on every GPU at once. Its arithmetic has been cleared against the reference on the CPU under
  AddressSanitizer over 6,000 attempts, and the cause is not yet known. The default kernel is unaffected so far.

### Credits
RandomX (BSD-3-Clause, tevador), code ported from CPPminer (MIT), Pearl Research Labs' zk-pow and pearl-blake3 (ISC)
with plonky2, and the NEB reference implementation and CUDA kernels (Apache-2.0,
[SilasEigen/neb](https://github.com/SilasEigen/neb)). See `NOTICE` in every package.
