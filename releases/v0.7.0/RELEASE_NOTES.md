## LIFEminer v0.7.0: Pearl arrives

### New: Pearl (PRL) on NVIDIA GPUs
* Mine Pearl with `-a pearl` (also `pearlhash`, `prl`). Dev fee **0.9 %**.
* It uses the official Pearl code (ISC licence) for everything consensus-critical: job keys, matrix commitments, V3 salted noise seeds, and plain proofs.
* At startup, each GPU's kernels are checked tile by tile against the official code. Every share is rebuilt and checked with the official Pearl verifier before it is sent.
* Runs on the CMP 30HX/40HX (no tensor cores needed) and RTX 20/30/40/50. It uses about 60 MB of VRAM.
* Pool support uses the standard Pearl stratum (AlphaPool, Kryptex, Suprnova). If a pool gives trouble, run with `--proto-debug` and post the log.

### HiveOS (Pearl)
* Hash algorithm: `pearlhash`
* Wallet template: `%WAL%.%WORKER_NAME%`
* Pool: `us1.alphapool.tech:5571`
* Pass: `x`
* Extra config arguments: `-a pearl`

### Platforms
* Pearl runs on Linux and HiveOS in this release. The Windows build has Quantus and Monero; Pearl for Windows comes next.
* Quantus and Monero are unchanged from v0.6.1.

### Downloads
| File | For |
|---|---|
| `lifeminer-0.7.0.tar.gz` | HiveOS custom miner |
| `lifeminer-0.7.0-linux-x64.tar.gz` | Linux |
| `LIFEminer-Setup-0.7.0.exe`, `lifeminer-0.7.0-windows-x64.zip` | Windows (Quantus, Monero) |

Verify the files with `SHA256SUMS.txt`.
