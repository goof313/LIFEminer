## LIFEminer v0.9.1: NEB added

### New: NEB (Neural Engine Byte) on NVIDIA GPUs
* Mine NEB with `-a neb` (also `nebhash`, `nebius`). Dev fee **0.9 %**.
* NEB's proof of work is unlike any other coin here: **every attempt is one deterministic integer training step of
  the neural network the chain itself owns** - two convolution branches over real Kepler and TESS exoplanet signals,
  26,000 weights in -8..7, 16 samples per attempt - and the lottery ticket is the BLAKE3 of the gradient digests it
  produces. There is no floating point anywhere, so every rig on the network agrees to the bit.
* **Works on Windows, Linux and HiveOS.** Any NVIDIA card from compute capability 7.5 up: CMP 30HX / 40HX,
  RTX 20 / 30 / 40 / 50, RTX A-series.
* **Every GPU proves itself before it mines.** At start, each card's digests and tickets are compared against the
  official NEB reference code; a card that disagrees is not used. Every share the GPU finds is then re-checked with
  that same reference code before it is sent, so a bad share never reaches your pool.
* **The dataset is fetched for you.** NEB needs the 16 MB `neb-datasets.bin`; the start scripts and the HiveOS
  runner download it once and the miner checks its BLAKE3. To use a copy you already have:
  `--neb-datasets /path/to/neb-datasets.bin`.
* **Pools:** 2miners (`neb.2miners.com:9494`, solo `9595`), pool.army (`stratum.neb.pool.army:3333`),
  k1pool (`eu.neb.k1pool.com:3370`), pearlhash.io (`neb-eu-1.pearlhash.io:10001`), HeroMiners, Suprnova, AriaBrain.
  Use a plain TCP port - TLS is not supported yet.
* New options: `--neb-datasets PATH`, `--neb-batch N` (attempts per GPU iteration, default 4096).

### Fixed since 0.9.0
NEB's share comparison is **inclusive**: an attempt is a share when its combined ticket is *at most* the target.
0.9.0 compared strictly, so the startup selftest rejected every GPU with "combined ticket mismatch (5 reported,
4 expected)" and NEB would not start. The kernels themselves were correct - every GPU matched the reference digests
exactly. **Use 0.9.1; 0.9.0 is superseded.**

### HiveOS flight sheet for NEB
| Field | Value |
|---|---|
| Miner name | `lifeminer` |
| Installation URL | `https://github.com/goof313/LIFEminer/raw/main/releases/v0.9.1/lifeminer-0.9.1.tar.gz` |
| Hash algorithm | `nebhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` (your `neb1...` address) |
| Pool URL | `neb.2miners.com:9494` |
| Pass | `x` |
| Extra config arguments | `-a neb` |

### One binary, five coins
| `-a` value | Coin | Hardware | Dev fee |
|---|---|---|---|
| `quantus` (default) | Quantus (QTC) | NVIDIA GPU | 1.5 % |
| `pearl` | Pearl (PRL) | NVIDIA GPU | 0.9 % |
| `neb` | NEB (Neural Engine Byte) | NVIDIA GPU | 0.9 % |
| `rx/0` | Monero (XMR) | CPU | 0.9 % |
| `zecnero` | Zecnero (ZMR) | CPU | 0.9 % |

The Windows build covers Quantus, NEB, Monero and Zecnero; Pearl runs on Linux and HiveOS.

### Credits
NEB's reference implementation, CUDA kernels and specifications are Apache-2.0 from
[SilasEigen/neb](https://github.com/SilasEigen/neb), whose repository explicitly permits use in a closed-source
miner. See `NOTICE` in every package.
