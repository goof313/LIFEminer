# Changelog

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
