# LIFEminer 0.11.0 — TLS on every algorithm

Encrypted pool connections, everywhere. Quantus, Pearl, NEB, Monero and Zecnero can all talk to a pool
over TLS, including the dev-fee connection.

## Using it

Put `stratum+ssl://` (or `stratum+tls://`) in front of the pool address, or keep the address and add `--tls`:

```
lifeminer -a neb -o stratum+ssl://us-east.lproute.com:3370 -u YOUR_WALLET.rig1 -p x
lifeminer -a neb -o us-east.lproute.com:3370 --tls -u YOUR_WALLET.rig1 -p x
```

On HiveOS, `--tls` goes in the flight sheet's extra config arguments. `--tls true` is accepted as well,
so a flight sheet copied from another miner works unchanged.

## Self-signed pool certificates

Mining pools almost always serve a self-signed certificate, so **certificate checking is off by default**.
The traffic is encrypted; the pool's identity is simply not proven, which is the same position every other
miner takes with its "allow self-signed certificates" switch — only here you don't have to find the switch.

If you want the identity checked too:

| Want | Use |
|---|---|
| Pin one exact certificate (works with self-signed pools) | `--tls-fingerprint <64 hex chars>` |
| Require a chain from a public CA | `--tls-verify` |
| Require a chain from your own or the pool's CA | `--tls-verify --tls-ca /path/ca.pem` |

Read a pool's fingerprint with:

```
openssl s_client -connect POOL:PORT </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

Drop the colons and pass it to `--tls-fingerprint`. Every connection logs the certificate it saw:

```
pool: TLS to POOL [TLS-ECDHE-RSA-WITH-AES-256-GCM-SHA384, CN=..., sha256:c95b9ac46a7aa6b8...]
```

A pinned fingerprint stops matching when the pool renews its certificate — re-read it before assuming
anything is wrong.

## NEB table-cache fix

0.10.4 could fall into rebuilding its sample tables over and over instead of mining - 30 kH/s on a
six-GPU rig, a sawtooth hashrate and the CPU busy at a load average of 2.6. The table cache trimmed
itself by dropping its lexicographically smallest key, which is always a slot-0 entry, so after four or
five blocks of model changes it kept throwing out the table the miner was about to use. The cache is now
per-slot and least-recently-used, and never evicts a table it has just built. Table contents are
unchanged (verified bit for bit against the known row hashes).

## Also in this release

- All three pool clients inside the miner now share one connection layer, so TLS, timeouts and reconnects
  behave identically on every algorithm.
- `--tls-verify` without `--tls-ca` falls back to the system CA bundle. If no bundle is found, or a
  `--tls-ca` file cannot be read, the connection is refused rather than quietly continuing unverified.
- `--probe` works over TLS.
- Links Mbed TLS 3.6.8 LTS (Apache-2.0), credited in NOTICE and shipped with its licence. NEB's reference
  licence now ships with the packages too.

## Downloads

| File | For |
|---|---|
| `lifeminer-0.11.0.tar.gz` | HiveOS custom miner |
| `lifeminer-0.11.0-linux-x64.tar.gz` | Linux |
| `lifeminer-0.11.0-windows-x64.zip` | Windows, portable |
| `LIFEminer-Setup-0.11.0.exe` | Windows installer |

NEB still needs `neb-datasets.bin` next to the miner; HiveOS fetches it automatically on first run.
