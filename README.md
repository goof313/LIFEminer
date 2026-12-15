# LIFEminer

**NVIDIA GPU miner for Quantus (QTC)**: self-tuning, HiveOS-ready, 1.5% dev fee.

- Built for **CMP 30HX / 40HX** and **RTX 20 / 30 / 40 / 50** series
- **Self-tuner:** carries 32 kernel versions and keeps testing them while it mines, switching to whatever is fastest on each of your GPUs
- **Self-test on startup:** every GPU is checked against the official Quantus test vectors before mining, and every share is verified on the CPU before it is sent
- Works with **Kryptex** and **Suprnova** Quantus pools
- One small Linux binary, no CUDA toolkit needed (NVIDIA driver 525 or newer)

---

## Download

Get the latest `lifeminer-X.Y.Z.tar.gz` from the **[Releases](../../releases)** page.

---

## HiveOS setup

### 1. Add your QTC wallet
**Wallets → Add Wallet**
- Coin: `QTC`
- Address: your Quantus wallet address

### 2. Create a flight sheet
**Flight Sheets → Create**
- Coin: `QTC`
- Wallet: your QTC wallet
- Pool: **Configure in miner**
- Miner: **Custom**, then click **Setup Miner Config**

| Field | Value |
|---|---|
| Miner name | fills in automatically from the URL |
| Installation URL | link to `lifeminer-X.Y.Z.tar.gz` from the latest release (right-click the file on the Releases page → Copy link) |
| Hash algorithm | `quantus` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `qtc.kryptex.network:7049` |
| Pass | `x` |
| Extra config arguments | leave empty |

Click **Apply Changes**, then **Create Flight Sheet**, and apply it to your rigs.

### 3. Check that it's working
Open **Hive Shell** and run `miner`. You should see:
1. `selftest PASSED` for every GPU
2. `pool: logged in`
3. `accepted` shares

Press `Ctrl+A` then `D` to leave the miner screen without stopping it.

---

## Pools

| Pool | Address |
|---|---|
| Kryptex | `stratum+tcp://qtc.kryptex.network:7049` |
| Suprnova | `stratum+tcp://quantus.suprnova.cc:7071` |

TLS ports are not supported yet; use the `stratum+tcp` ports above.

---

## Linux (without HiveOS)

```bash
tar xzf lifeminer-X.Y.Z.tar.gz
cd lifeminer
./lifeminer -a quantus -o stratum+tcp://qtc.kryptex.network:7049 -u YOUR_QTC_WALLET.rig1 -p x
```

---

## Options

| Option | What it does |
|---|---|
| `-a quantus` | algorithm |
| `-o URL` | pool address |
| `-u WALLET.WORKER` | your wallet and worker name |
| `-p x` | pool password |
| `-d 0,1,2` | use only these GPUs |
| `--selftest` | check the GPU kernels and exit |
| `--benchmark` | measure hashrate without a pool |
| `--tune` | test every kernel version now and save the fastest |
| `--no-tune` | turn off the self-tuner |
| `--kernel NAME` | force one kernel version |
| `--api-port N` | local stats API port (default 4068) |

---

## Self-tuner

LIFEminer starts mining right away. In the background it gives other kernel versions short trials (about 25 seconds each, still mining real shares) and switches whenever one is faster on that GPU. After trying them all, it re-checks the best ones every 20 minutes. What it learns is saved in `lifeminer-tune.txt`, so it keeps improving across restarts.

Log lines look like:
```
autotune: GPU1 mining_v1_AFF 121.4 MH/s beats mining_main 107.1 -> switching (+13.4%)
```

---

## Dev fee

**1.5%**: LIFEminer mines 90 seconds of every 100 minutes for the developer, on a separate pool connection. Each fee window is shown in the log as `devfee`.

---

## Verify your download

Each release lists the SHA-256 checksum of its file. Check it with:
```bash
sha256sum lifeminer-X.Y.Z.tar.gz
```

---

## License

LIFEminer is closed-source software. All rights reserved. You may download and use it to mine; you may not modify, reverse engineer or redistribute it.

The Quantus kernel includes code adapted from [Quantus-Network/quantus-miner](https://github.com/Quantus-Network/quantus-miner) under the Apache License 2.0; see `LICENSE-APACHE` and `NOTICE` inside the download.
