## LIFEminer v0.8.0: Zecnero added

### New: Zecnero (ZMR) on the CPU
* Mine Zecnero with `-a zecnero` (also `zmr`, `rx/zecnero2`, `randomzecnero`). Dev fee **0.9 %**.
* It runs on the same RandomX engine as Monero: RandomX program version 2 under Zecnero's own Argon2 salt,
  with the result wrapped in BLAKE2b-256, exactly as the [Zecnero protocol paper](https://zecnero.org/zecnero-protocol.pdf) specifies.
* Needs about 2.5 GB of free memory. Enable huge pages for full speed.
* **Use the pool's plain port 3333.** LIFEminer has no TLS yet, so the TLS port 3334 will not connect.
* Your address must be the unified `nu1...` form, optionally followed by `.worker`.

### One binary, four coins
| `-a` value | Coin | Hardware | Dev fee |
|---|---|---|---|
| `quantus` (default) | Quantus (QTC) | NVIDIA GPU | 1.5 % |
| `pearl` | Pearl (PRL) | NVIDIA GPU | 0.9 % |
| `rx/0` | Monero (XMR) | CPU | 0.9 % |
| `zecnero` | Zecnero (ZMR) | CPU | 0.9 % |

The Windows build covers Quantus, Monero and Zecnero; Pearl runs on Linux and HiveOS.

### HiveOS (Zecnero)
* Hash algorithm: `randomzecnero`
* Wallet template: `%WAL%.%WORKER_NAME%`
* Pool: `stratum.zecnero.org:3333`
* Pass: `x`
* Extra config arguments: `-a zecnero`

### Unchanged
Quantus and Pearl are the same as v0.7.4, and Monero is unchanged - verified against the unmodified official RandomX build.

Verify the files with `SHA256SUMS.txt`.
