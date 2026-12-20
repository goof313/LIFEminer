# Changelog

## 0.8.0
- **Zecnero (ZMR, `rx/zecnero2`)** CPU mining, dev fee 0.9 %
  - RandomX program version 2 under Zecnero's Argon2 salt, result wrapped in BLAKE2b-256, per the Zecnero protocol paper
  - 140-byte header blob with the nonce at byte 108; pool algorithm `rx/zecnero2`, HiveOS `randomzecnero`
  - the official RandomX test vector still runs at every start, before the coin's salt is applied
- Windows build now covers Quantus, Monero and Zecnero (Pearl stays Linux/HiveOS)
- HiveOS stats report the algorithm the miner is actually running

## 0.7.4
- Pearl: several kernels per GPU, selftested and timed at start; the fastest is kept
  - CMP 30HX/40HX: integer-multiply kernel (dp4a is throttled on CMP): 0.32 -> 2.2 TH/s (30HX), 0.51 -> 3.3 TH/s (40HX)
  - RTX A-series / RTX 30-50: int8 tensor-core kernel (mma.sync m16n8k32, cp.async, ldmatrix): 1.58 -> 7.4 TH/s (A400)
- New options `--pearl-kernel`, `--pearl-tensor`
- Quantus and Monero unchanged

## 0.7.0
- **Pearl (PRL, pearlhash)** on NVIDIA GPUs (`-a pearl`), dev fee 0.9 %
  - official Pearl code for commitments, noise and proofs; every share verified before submit
  - startup GPU selftest against the official code; works without tensor cores (CMP 30HX/40HX)
  - standard Pearl stratum (AlphaPool, Kryptex, Suprnova); V3 salted noise seeds
- Pearl is Linux and HiveOS only in this release; the Windows build keeps Quantus and Monero
- New option `--proto-debug` (prints pool traffic)

## 0.6.1
- Monero (RandomX, `-a rx/0`) CPU mining, dev fee 0.9 %
- Windows: setup program and portable zip
- Linux: package with `install.sh` (huge pages, systemd service)
- HiveOS: CPU hashrate stats for Monero
- Quantus: experimental kernels removed; default `mining_nl3` unchanged
- New options: `-t`, `--rx-light`, `--no-huge-pages`, `--no-affinity`, `--benchmark N`, `-V`

## 0.5.2
- Quantus nonce-line kernel `mining_nl3` (+18-20 % on CMP, +10 % on RTX A400)
- Startup banner

## 0.5.x and earlier
- Quantus (QPoW) NVIDIA miner with per-GPU auto-tuning, HiveOS custom-miner package, 1.5 % dev fee
