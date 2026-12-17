## LIFEminer v0.7.4: Quantus, Pearl and Monero

### Pearl (PRL): much faster
Each GPU now tests and times several kernels at startup (about 10-20 s) and keeps the fastest:
* **CMP 30HX / 40HX:** an integer-multiply kernel. The CMP firmware throttles dp4a, so this kernel avoids it.
* **RTX A-series / RTX 30 / 40 / 50:** an int8 tensor-core kernel (Ampere-native `mma.sync` with async copies and `ldmatrix`).

Measured on a HiveOS rig, Pearl on AlphaPool:

| Card | v0.7.0 | v0.7.4 |
|---|---|---|
| CMP 30HX | 0.32 TH/s | **2.2 TH/s** |
| CMP 40HX | 0.51 TH/s | **3.3 TH/s** |
| RTX A400 | 1.58 TH/s | **7.4 TH/s** |

Every kernel is selftested against the official Pearl code before it is used. Every share is still rebuilt and verified with the official Pearl verifier before it is sent.

New options:
* `--pearl-kernel NAME` forces a kernel (for example `imad` or `mma3`).
* `--pearl-tensor` also tries the tensor-core kernel on CMP 40HX/50HX cards.

### Unchanged
* Quantus: same kernel as v0.5.2 / v0.6.x. Dev fee 1.5 %.
* Monero (CPU): same as v0.6.1. Dev fee 0.9 %.
* Pearl dev fee: 0.9 %.
* Pearl runs on Linux and HiveOS. The Windows build has Quantus and Monero.

### HiveOS (Pearl)
* Installation URL: `https://github.com/goof313/LIFEminer/raw/main/releases/v0.7.4/lifeminer-0.7.4.tar.gz`
* Hash algorithm: `pearlhash`
* Wallet template: `%WAL%.%WORKER_NAME%`
* Pool: `us1.alphapool.tech:5571`
* Pass: `x`
* Extra config arguments: `-a pearl`
