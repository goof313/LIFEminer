<p align="center">
  <img src="lifeminer-logo.png" alt="LIFEminer: Quantus, Pearl and NEB on NVIDIA GPUs, Monero and Zecnero on CPU, for Windows, Linux and HiveOS" width="860">
</p>

<p align="center">
<a href="releases/v0.11.6"><img alt="download v0.11.6" src="https://img.shields.io/badge/download-v0.11.6-2ea043?style=for-the-badge"></a>
<img alt="platforms" src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20HiveOS-1f6feb?style=for-the-badge">
<a href="https://discord.gg/HrK7NfWHCa"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
</p>

---

## Algorithms

| Coin | Algorithm | Hardware | Dev fee | `-a` value |
|---|---|---|---|---|
| **Quantus (QTC)** | QPoW (Poseidon2) | NVIDIA GPU | 1.5 % | `quantus` |
| **Pearl (PRL)** | pearlhash (NoisyGEMM) | NVIDIA GPU | 0.9 % | `pearl` |
| **NEB (Neural Engine Byte)** | nebhash v2 (neural training step) | NVIDIA GPU | 0.9 % | `neb` |
| **Monero (XMR)** | RandomX | CPU (x86-64) | 0.9 % | `rx/0` |
| **Zecnero (ZMR)** | RandomX (`rx/zecnero2`) | CPU (x86-64) | 0.9 % | `zecnero` |

**Quantus GPUs:** CMP 30HX / 40HX / 50HX, RTX 20 / 30 / 40 / 50 series, RTX A-series.
The NVIDIA driver is enough (no CUDA toolkit needed).
Each GPU is auto-tuned on first start, and the result is saved in `lifeminer-tune.txt`.

**Pearl:**
- **GPUs:** works on every NVIDIA card from the CMP 30HX/40HX and RTX 20 series up; no tensor cores are needed.
- **Startup check:** each GPU's kernels are checked against the official Pearl code before mining.
- **Every share is verified before it's sent:** it's rebuilt and checked with the official Pearl verifier, so bad shares never reach the pool.
- **Picks the fastest kernel per GPU at startup:** integer-multiply kernels on CMP cards, which beat dp4a there because the CMP firmware throttles it, and int8 tensor cores on RTX / A-series cards. Measured: CMP 30HX 2.2 TH/s, CMP 40HX 3.3 TH/s, RTX A400 7.4 TH/s.
- **Pools:** AlphaPool, Kryptex and Suprnova, using the standard Pearl stratum. Pearl runs on Windows, Linux and HiveOS as of v0.11.6; the Windows build has been linked and checked but not yet run on a Windows machine with an NVIDIA card, so please report anything odd.

**NEB:** every attempt is one deterministic integer **training step** of the neural network the chain itself owns -
two convolution branches over real Kepler and TESS exoplanet signals, 26,000 weights in -8..7 - and the ticket is
the BLAKE3 of the resulting gradient digests. No floating point anywhere, so every rig agrees to the bit.
- **GPUs:** any NVIDIA card from compute capability 7.5 up: CMP 30HX / 40HX, RTX 20 / 30 / 40 / 50, RTX A-series.
- **Runs on Windows, Linux and HiveOS.**
- **Startup check:** every GPU is proved against the official NEB reference code before it is allowed to mine, and
  each share it reports is re-checked with that same reference code before it goes to the pool.
- **Dataset:** NEB needs the 16 MB `neb-datasets.bin`. The start scripts and the HiveOS runner fetch it once by
  themselves and check its BLAKE3; you can also point at a copy with `--neb-datasets /path/to/neb-datasets.bin`.
- **Two kernels, the fast one by default.** NEB ships a kernel that runs all sixteen samples of an attempt through
  the network on the GPU, and one that works from a table of per-sample gradients: the host evaluates each sample
  once per model and an attempt adds its sixteen rows. The table kernel is about a hundred times less GPU work per
  attempt for bit-identical tickets, and is what LIFEminer uses (`--neb-kernel scan` for the other one). Measured on
  a six-GPU rig the table kernel took it from **20 kH/s to 3.38 MH/s** - 168 times - at 713 W from the wall.
  Building a table costs about 1.5 seconds of CPU per model change, once for the whole rig; the host sits near idle
  while mining (load average 0.26 on a rig board).

| GPU | hashrate | board power | efficiency |
|---|---|---|---|
| RTX A400 | 222.5 kH/s | 45 W | 4.9 kH/W |
| CMP 30HX (each of four) | 572-580 kH/s | 94-96 W | 6.0 kH/W |
| CMP 40HX | 863.4 kH/s | 143 W | 6.0 kH/W |
| **rig** | **3.38 MH/s** | 568 W (713 W at the wall) | **6.0 kH/W** |

Efficiency is flat across the CMP cards, so NEB scales with power on them: every card above sits at the power limit
it was given, not at a clock wall.
- **Pools:** 2miners, pool.army, k1pool, pearlhash.io, LuckyPool, HeroMiners, Suprnova, AriaBrain. Both stratum
  dialects are handled - `neb-pool/2` with its nineteen-field jobs and `mining.get_model`, and the `neb-pool/1` form
  where the pool pushes the weights and names them in `weights_hashes` - including model deltas, weights sent as hex
  or base64, packed or one byte per weight, and submits with hex `time`/`nonce` when a pool insists. Use a plain TCP
  port; TLS is not supported yet.

**Monero:** RandomX fast mode with JIT, huge/large pages, hardware AES, and thread pinning.
LIFEminer checks itself against the official RandomX test vector on every start, and verifies its dataset after every seed change.

**Zecnero:** the same RandomX engine, running Zecnero's `rx/zecnero2` - RandomX program version 2 under
Zecnero's own Argon2 salt, with the result wrapped in BLAKE2b-256, exactly as the
[Zecnero protocol paper](https://zecnero.org/zecnero-protocol.pdf) specifies.
Needs about 2.5 GB of free memory, like Monero. Each hash is heavier than Monero's, so the hashrate per thread is lower.
*Use the pool's plain port 3333: LIFEminer has no TLS yet, so port 3334 will not connect.*

## Download

Latest: **v0.11.6** ([release notes](releases/v0.11.6/RELEASE_NOTES.md)). Click a file to download it:

| File | For |
|---|---|
| [`LIFEminer-Setup-0.11.6.exe`](https://github.com/goof313/LIFEminer/raw/main/releases/v0.11.6/LIFEminer-Setup-0.11.6.exe) | Windows installer (no admin needed; Start-menu shortcuts and an uninstaller) |
| [`lifeminer-0.11.6-windows-x64.zip`](https://github.com/goof313/LIFEminer/raw/main/releases/v0.11.6/lifeminer-0.11.6-windows-x64.zip) | Windows portable |
| [`lifeminer-0.11.6-linux-x64.tar.gz`](https://github.com/goof313/LIFEminer/raw/main/releases/v0.11.6/lifeminer-0.11.6-linux-x64.tar.gz) | Linux (any x86-64 distro with glibc 2.17+), includes `install.sh` |
| [`lifeminer-0.11.6.tar.gz`](https://github.com/goof313/LIFEminer/raw/main/releases/v0.11.6/lifeminer-0.11.6.tar.gz) | HiveOS custom miner |
| [`SHA256SUMS.txt`](releases/v0.11.6/SHA256SUMS.txt) | Checksums |

Older versions are on the [Releases](../../releases) page.

## Quick start

### Windows
1. Run `LIFEminer-Setup-0.11.6.exe`, or unzip the portable zip.
2. Edit `start-neb.bat`, `start-monero.bat` or `start-quantus.bat` and put in your wallet.
3. Double-click the file. The installer also adds Start-menu shortcuts.

> Windows Defender flags almost every miner. If `lifeminer.exe` disappears, add the LIFEminer folder as an exclusion.
> For full Monero speed, run `start-monero.bat` once as Administrator (this grants large pages), then reboot.

### Linux
```bash
tar xzf lifeminer-0.11.6-linux-x64.tar.gz && cd lifeminer-0.11.6-linux
nano start-neb.sh             # or start-monero.sh / start-pearl.sh: put in your wallet
./start-neb.sh
# or install to /opt/lifeminer, with an optional systemd service:
sudo ./install.sh --service
```

### HiveOS
Create a flight sheet with **Miner → Custom → Setup Miner Config**:

| Field | Quantus | Monero |
|---|---|---|
| Miner name | `lifeminer` | `lifeminer` |
| Installation URL | `https://github.com/goof313/LIFEminer/raw/main/releases/v0.11.6/lifeminer-0.11.6.tar.gz` | same |
| Hash algorithm | `quantus` | `randomx` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` | `%WAL%` |
| Pool URL | your Quantus pool | e.g. `pool.supportxmr.com:3333` |
| Pass | `x` | `%WORKER_NAME%` |
| Extra config arguments | *(empty)* | `-a rx/0` |

**Zecnero** uses the same Installation URL, with these settings:
- Hash algorithm: `randomzecnero`
- Wallet and worker template: `%WAL%.%WORKER_NAME%` (your address must be the unified `nu1...` form)
- Pool URL: `stratum.zecnero.org:3333` (plain port; the TLS port 3334 is not supported yet)
- Pass: `x`
- Extra config arguments: `-a zecnero`

**NEB** uses the same Installation URL, with these settings:
- Hash algorithm: `nebhash`
- Wallet and worker template: `%WAL%.%WORKER_NAME%` (your `neb1...` address)
- Pool URL: `neb.2miners.com:9494` (solo: `9595`; also `stratum.neb.pool.army:3333`, `eu.neb.k1pool.com:3370`, `neb-eu-1.pearlhash.io:10001`)
- Pass: `x`
- Extra config arguments: `-a neb`

The rig downloads `neb-datasets.bin` (16 MB) by itself the first time it starts. If the rig has no outbound
access, drop the file into `/hive/miners/custom/lifeminer/` yourself, from
[the NEB release](https://github.com/SilasEigen/neb/releases/latest/download/neb-datasets.bin).

**Pearl** uses the same Installation URL, with these settings:
- Hash algorithm: `pearlhash`
- Wallet and worker template: `%WAL%.%WORKER_NAME%`
- Pool URL: `us1.alphapool.tech:5571` (AlphaPool; `us2`/`eu1`/`ru1`/`sg1` are its other regions)
- Pass: `x`
- Extra config arguments: `-a pearl`

For Monero and Zecnero, enable huge pages on the rig once by running `hugepages -rx`.

## Command line

```
lifeminer -a quantus -o stratum+tcp://POOL:PORT -u WALLET.worker -p x
lifeminer -a pearl   -o us1.alphapool.tech:5571  -u PRL_WALLET.worker -p x
lifeminer -a neb     -o neb.2miners.com:9494     -u neb1WALLET.worker -p x
lifeminer -a rx/0    -o pool.supportxmr.com:3333 -u WALLET -p worker
lifeminer -a zecnero -o stratum.zecnero.org:3333 -u nu1WALLET.worker -p x
```

| Option | Description |
|---|---|
| `-a, --algo` | `quantus` (default), `pearl` (also `pearlhash`, `prl`), `neb` (also `nebhash`, `nebius`), `rx/0` (also `monero`, `xmr`, `randomx`), or `zecnero` (also `zmr`, `rx/zecnero2`, `randomzecnero`) |
| `--proto-debug` | Print the pool traffic (send this when a pool has trouble) |
| `--pearl-kernel NAME` | Pearl: force a kernel (e.g. `imad`, `mma3`); default is the fastest per GPU |
| `--neb-datasets PATH` | NEB: where `neb-datasets.bin` is (default: next to the miner) |
| `--neb-kernel K` | NEB: `table` (default, far less GPU work per attempt) or `scan` |
| `--neb-batch N` | NEB: attempts per GPU iteration (default 4096) |
| `--neb-launch N` | NEB: attempts per kernel launch (default 64) |
| `--neb-stress N` | NEB: hammer the GPUs for N seconds with no pool, to reproduce a fault |
| `--neb-rowtest` | NEB: build the sample tables, print their hashes and exit |
| `LM_NEB_SIMD=scalar\|sse\|avx2` | NEB: environment variable forcing a narrower instruction set for the sample-table build, to compare paths on one machine. It can only lower what the CPU reports. |
| `-o` / `-u` / `-p` | pool / wallet(.worker) / password |
| `--tls` | Use TLS even when the url says `stratum+tcp` |
| `--tls-verify` | Require a valid certificate chain (off by default) |
| `--tls-ca PATH` | PEM file of the CA to trust |
| `--tls-fingerprint HEX` | Accept only this exact certificate (sha256) |
| `-d 0,2,3` | Quantus, Pearl, NEB: GPUs to use |
| `-t N` | Monero: CPU threads (default: one per 2 MB of L3 cache) |
| `--rx-light` | Monero: 256 MB light mode for small-RAM boards (much slower) |
| `--no-huge-pages`, `--no-affinity` | Monero: turn off large pages or thread pinning |
| `--benchmark [N]` | Hash a dummy job for N seconds, no pool needed |
| `--api-port N` | JSON stats at `http://127.0.0.1:N` (default 4068) |
| `-V`, `-h` | Version / all options |

## Encrypted pool connections (TLS)

Every algorithm can talk to a pool over TLS. Put `stratum+ssl://` (or `stratum+tls://`) in front of the
pool address, or keep the address as it is and add `--tls`:

```
lifeminer -a neb -o stratum+ssl://us-east.lproute.com:3370 -u YOUR_WALLET.rig1 -p x
lifeminer -a neb -o us-east.lproute.com:3370 --tls -u YOUR_WALLET.rig1 -p x
```

The dev-fee connection follows the same setting, so it is encrypted too.

**Certificate checking is off by default, on purpose.** Most mining pools serve a self-signed
certificate, so demanding a signed chain would simply refuse to connect - which is why other miners
all have a "allow self-signed certificates" switch. LIFEminer's default already allows them: the
traffic is encrypted, but the pool's identity is not proven.

If you want the identity checked as well, pick one of these:

| Want | Use |
|---|---|
| Pin one exact certificate (works with self-signed pools) | `--tls-fingerprint <64 hex chars>` |
| Require a proper chain from a public CA | `--tls-verify` |
| Require a chain from your own/the pool's CA | `--tls-verify --tls-ca /path/ca.pem` |

To get a pool's fingerprint:

```
openssl s_client -connect us-east.lproute.com:3370 </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256
```

Drop the colons from what it prints and pass it to `--tls-fingerprint`. LIFEminer logs the
certificate it saw on every connection, so you can check it matches:

```
pool: TLS to us-east.lproute.com [TLS-ECDHE-RSA-WITH-AES-256-GCM-SHA384, CN=..., sha256:c95b9ac46a7aa6b8...]
```

A pinned fingerprint changes when the pool renews its certificate, so if a connection suddenly
stops with a fingerprint mismatch, re-read it before assuming the worst.

## Help and chat

Questions, bug reports, hashrate numbers, pool trouble - come to the Discord:

**https://discord.gg/HrK7NfWHCa**

If a pool will not take your shares, run the miner with `--proto-debug` and bring the log along; it
prints the pool traffic and usually shows the problem straight away.

## Dev fee
LIFEminer mines for the developer **1.5 %** of the time on Quantus and **0.9 %** on Pearl, NEB, Monero and Zecnero.
This happens in one short window every 100 minutes, on the pool you configured, and the log shows each window.
The fee is what pays for development; thank you for mining with LIFEminer.

## Notes
* TLS is supported on every algorithm - see [Encrypted pool connections](#encrypted-pool-connections-tls). Plain TCP ports work as before.
* LIFEminer is closed source and distributed as binaries only.
* It contains RandomX (BSD-3-Clause, © tevador; with a small LIFEminer change that makes the Argon2 salt settable at run time, so one build mines both Monero and Zecnero), code ported from CPPminer (MIT, © foolzhz), Pearl Research Labs' zk-pow / pearl-blake3 (ISC) with plonky2 (MIT/Apache-2.0), the NEB reference implementation and CUDA kernels (Apache-2.0, [SilasEigen/neb](https://github.com/SilasEigen/neb)), and Mbed TLS (Apache-2.0). See `NOTICE` in every package.
