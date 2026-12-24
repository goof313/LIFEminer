# Changelog

## 0.11.8
- **NEB measures attempts per launch on each card** instead of using one default for every GPU. It runs
  right after the selftest, while the models are already on the card: 1.5 s of warm-up then 2.5 s of timing
  per candidate from 4,096 to 65,536, fastest kept, saved to `lifeminer-neb-tune.txt` so it costs about
  20 s once. `--neb-tune` measures again, `--no-neb-tune` keeps the defaults, and passing `--neb-batch` or
  `--neb-launch` turns it off. The warm-up is the point: a card whose memory has dropped to its idle clock
  benchmarks several times slower than the same card under load.
- **Each card's core and memory clock, and its power draw, are logged** beside its banner line, read
  through NVML and best-effort - nothing is said about clocks if NVML is unavailable. A log that does not
  record the clocks cannot be compared with another one.

## 0.11.6
- **NEB sample tables are built on the GPU.** One block per sample, in the memory of the card that will use
  it, so the table never crosses the bus and the host CPU leaves the hot path. On a six-GPU rig with a
  Celeron G3930 the per-block pause fell from about 1.8 s to about 0.2 s, and all six cards build at once.
  The rows are byte-identical to the C reference's: verified byte for byte before release, and verified on
  every start by the GPU selftest, which checks 16 digests and 5 tickets per card against the official code
  using the table the GPU built. A card that cannot load or run the builder falls back to host-built tables
  with a warning; `--neb-rows-cpu` forces the host path.
- **NEB `--benchmark` works.** It used to demand `-o` and `-u` and print the usage text, so hashing without
  a pool was impossible for this algorithm no matter what the help said.
- Host-built tables are vectorised, for the fallback path and for machines without a GPU: AVX-512 2.4x,
  AVX2 1.9x, SSE4.1 1.7x, chosen from what the CPU reports. Identical tables on every path, and the miner
  logs the processor and the path it took.
- CPU capability is read with CPUID directly; `__builtin_cpu_supports` reported no AVX2 on a CPU that has
  it under this build, which would have shipped the slow path silently.
- NEB: a LINEAR layer's gradient was computed for every sample and discarded, because the table stores that
  layer's factors rather than the outer product. It is no longer computed.
- `--neb-rows N` builds the table from the first N samples only, to measure what the table reads cost. It
  is a benchmark experiment and the miner refuses to mine with it.

## 0.11.3
- **Pearl now builds for Windows**, so all five algorithms run from every package. Earlier Windows builds
  accepted `-a pearl` and then pointed you at the Linux or HiveOS package.
- **NEB sample tables build about twice as fast.** The per-sample gradient is vectorised and the miner
  picks the widest instruction set the CPU actually has: AVX-512 2.4x, AVX2 1.9x, SSE4.1 1.7x, otherwise
  unchanged. Every path produces byte-identical tables, verified against the untouched reference over all
  13,404 real samples of slot 0 and five random models; the row hashes do not move. On a six-GPU rig with
  a Celeron G3930 the per-block pause fell from ~3.2 s to ~1.4 s.
- The miner logs the processor and the path chosen, and `LM_NEB_SIMD=scalar|sse|avx2` forces a narrower
  one so the paths can be compared on a single machine. It can only lower what the CPU reports.
- CPU capability is read with CPUID directly. `__builtin_cpu_supports` reported no AVX2 on a CPU that has
  it under this build, which would have shipped the slow path silently.
- NEB: a LINEAR layer's gradient was computed for every sample and thrown away, since the sample table
  stores that layer's factors rather than the outer product. It is no longer computed.

## 0.11.0
- **NEB: fixed the sample-table cache evicting the table the miner was using.** The cache was a map keyed
  `slot:modelhash` and trimmed by erasing its first entry, which is the lexicographically smallest key -
  always a slot-0 one. Once more than eight models had gone by (four or five blocks), every insert threw
  out a slot-0 table, often the live one, while slot-1 entries were never trimmed at all. The GPUs then
  spent their time rebuilding tables instead of mining: 30 kH/s on the six-GPU rig, a sawtooth hashrate
  and a CPU load average of 2.6. The cache is now per-slot, least-recently-used, and never evicts the
  entry it has just built; it holds this block's model, the previous one, and the dev-fee job's.
- **TLS for every algorithm.** Quantus, Pearl, NEB, Monero and Zecnero can all connect over TLS, with
  `stratum+ssl://` / `stratum+tls://` urls or the new `--tls` flag. The dev-fee connection uses the same
  setting. All three pool clients in the miner now share one connection layer, so TLS behaves identically
  on each.
- Certificate checking is off by default, because pool certificates are normally self-signed; `--tls-verify`
  requires a chain, `--tls-ca PATH` supplies the CA to trust, and `--tls-fingerprint HEX` pins one exact
  certificate (the right choice for a self-signed pool). The certificate seen is logged on every connection.
- `--tls-verify` with no `--tls-ca` falls back to the system CA bundle; if neither a bundle nor a readable
  `--tls-ca` file is found, the connection is refused rather than quietly continuing unverified.
- `--probe` works over TLS too.
- Links Mbed TLS 3.6.8 (Apache-2.0), credited in NOTICE.

## 0.10.4
- NEB: the table kernel now launches 65,536 attempts at a time instead of 64, and allocates no scratch buffer. It had
  inherited the small launch the scan kernel needs for its per-attempt scratch, which cost 128 launch-and-sync round
  trips per iteration per GPU - high host CPU load with the GPUs idling between launches. Saves 14 MB of VRAM per GPU.
- Measured on the six-GPU rig after this change: **3.38 MH/s** at 713 W (A400 220 kH/s, CMP 30HX 570-579 each, CMP
  40HX 865), CPU load average 0.26 - against 20.15 kH/s and a load average of 6 on the scan kernel.

## 0.10.3
- Packaged documentation brought up to date: the README in every package and the HiveOS README now cover NEB, both
  of its kernels, the measured rates and the new options. No code change from 0.10.2.

## 0.10.2
- NEB: build each sample table once and share it. Every GPU was building the same table at the same time - six copies
  of a 14 s job competing for the cores; now one is built at a time, about 1.5 s per model.
- Measured with the table kernel on a six-GPU rig: 20.15 kH/s -> 745 kH/s.

## 0.10.1
- NEB: actually enable the table kernel. In 0.10.0 the change to the default silently did not apply, so it still ran
  the scan kernel. The kernel in use is now logged at startup (`NEB: per-sample table kernel`).

## 0.10.0
- **NEB now uses the per-sample table kernel by default** (`--neb-kernel table`; `scan` for the previous one). The
  host evaluates each sample once per model and uploads one row per sample; an attempt adds its sixteen rows, clips
  and hashes - about 26,000 adds instead of 2.9 million multiply-adds, for bit-identical tickets.
  - verified against the C reference on the CPU (every digest identical, ASAN-clean), and the row tables checked
    byte for byte against a separate sequential implementation
  - about 2 s + 1 s of host CPU per model change, parallel across cores, shared by every GPU in the rig
  - tables are 47.7 MB and 25.2 MB; the previous kernel needed 110 MB of scratch per GPU
- New `--neb-rowtest` prints the row-table hashes and exits.

## 0.9.12
- NEB: bounded the scan kernel's walk over a layer's input sources. The loop indexed a two-element `src` array with
  no limit, so a plan in constant memory that is not what the host uploaded makes it read past that array and build
  a pointer at an arbitrary distance - the `an illegal memory access` seen on a six-GPU rig. Bit-identical for a
  valid plan (checked on the CPU against the reference over 600 attempts), and a clamp is now reported and logged
  instead of faulting.

## 0.9.11
- NEB: new `--neb-ptx` - have the driver compile the kernels from PTX instead of using the cubins LIFEminer builds
  with `ptxas -O3`. A rig that faults with the cubin but runs with `--neb-ptx` points at our compilation rather than
  at the kernel source.

## 0.9.10
- NEB: every device buffer now carries 64 KB of slack. They were sized to the exact byte the kernel needs, so any
  overrun at all was an illegal access; the kernel itself ran 6,000 attempts on the real dataset under
  AddressSanitizer with no out-of-bounds access and digests matching the reference exactly.

## 0.9.9
- NEB: the default is now 64 attempts per kernel launch instead of 512. The scan kernel faults with an illegal memory
  access at 512 on a six-GPU rig (A400 + CMP 30HX/40HX, driver CUDA 13.0) while being exact at 8; 64 still fills every
  supported card. `--neb-launch N` changes it.
- NEB: such a fault latches on the device - `cuCtxCreate` returns it too - so a card that faults is stopped at once
  rather than retried, and the miner exits when all are stopped so the watchdog restarts it.

## 0.9.8
- NEB: numeric job fields are accepted as a JSON number, a decimal string or a hex string. pearlhash.io sends one of
  them as a string, and the uncaught JSON type error terminated the miner outright.
- NEB: no pool message can end the run any more - one that cannot be read is logged and skipped.
- NEB: when a new job's model weights are not held yet, mining pauses instead of continuing on the previous block's
  job, which was wasted work.

## 0.9.7
- NEB: new `--neb-stress N` - run the mining launch pattern for N seconds with reference-generated models and no pool,
  to tell a fault in the launches apart from anything a pool sends. Reports attempts survived and the rate per GPU.
- NEB: a failed model upload now counts towards the retry and context-rebuild path; before it looped once a second
  forever once a context had gone bad.

## 0.9.6
- NEB: new `--neb-launch N` (attempts per kernel launch, 1-512, default 512). The scratch buffer is sized to it, so
  it is a safe knob for a rig whose scan kernel faults with `an illegal memory access`; try 64.
- NEB: a card that keeps faulting halves its own launch size at each context rebuild (down to 8) before touching the
  per-iteration batch, so it settles on a working size by itself.
- NEB: the startup line reports the blocks per launch alongside the scratch size.

## 0.9.5
- NEB: every CUDA call in the mining path now names its error, and each scan and combine launch is synchronised and
  checked on the spot - 0.9.4 only covered launch errors, while a kernel that faults mid-run surfaces at
  `cuCtxSynchronize`, which still logged nothing useful.
- NEB: a GPU that keeps faulting halves its own attempts per iteration (to a floor of 512) at each context rebuild.
- NEB: pool weights are validated as 4-bit values; a blob of the right length holding anything else is refused.

## 0.9.4
- NEB: a kernel failure now logs the CUDA error, the stage, the slot, the nonce and the launch shape.
- NEB: a faulting GPU is retried and, after three failures in a row, its context is destroyed and rebuilt (modules,
  buffers, datasets, selftest) instead of being dropped for the rest of the run.
- NEB: the speed line marks a stopped GPU as `(stopped)` with a zero rate rather than repeating its last good
  hashrate, and the miner exits once every GPU has stopped so the rig's watchdog restarts it.
- `--neb-batch N` is documented as the knob to lower if a card faults under load.

## 0.9.3
- **NEB on LuckyPool** (`*.lproute.com:3370`): its `neb-pool/1` jobs carry `weights_hashes`, `slots` and `target`
  rather than a `model` field, it pushes the weights with `mining.set_model` and does not support `mining.get_model`.
  All of that is handled now, including weights sent as hex or base64 and packed or one signed byte per weight,
  the extranonce taken from the `mining.subscribe` reply, and an automatic switch to hex `time`/`nonce` in submits
  when a pool refuses the numeric form.
- The mock pool (`tools/mockpool_neb.py --dialect luckypool`) reproduces that dialect, so both it and the v2 dialect
  are tested end to end with every share verified against the official reference code.

## 0.9.2
- NEB: work with pools that send no model in the job (LuckyPool and other `neb-pool/1` pools). Such a job is now held
  while the weights are fetched per slot with `mining.get_model` (retried with a numeric slot argument if the pool
  rejects the string form) or taken from a pushed `mining.set_model`; before, the job was discarded and the rig idled.
- NEB: when a job has no model field, the log lists the fields it did have, to make an unknown dialect reportable.

## 0.9.1
- NEB: fixed the share comparison. The consensus rule is inclusive - an attempt is a share when its combined ticket
  is **at most** the target (`spec/combined-ticket.md`) - but LIFEminer compared strictly, in the startup selftest
  and in the check it runs before submitting. The selftest therefore refused every GPU with
  "combined ticket mismatch (5 reported, 4 expected)" and 0.9.0 could not mine NEB at all. The kernels were correct:
  all six GPUs on the test rig matched the reference digests exactly.
- 0.9.0 is superseded; use this build. Quantus, Pearl, Monero and Zecnero are unchanged in both.

## 0.9.0
- **NEB (Neural Engine Byte, `nebhash` v2)** on NVIDIA GPUs (`-a neb`), dev fee 0.9 %
  - every attempt is one deterministic integer training step of the chain's own network (KEP1: two 1D-convolution
    branches over 784 Kepler/TESS inputs, 26,000 weights in -8..7, 16 samples per attempt), all integer, no floating point
  - two-slot combined ticket `BLAKE3(digest_0 || digest_1 || key)`, compared as a 256-bit little-endian number
  - official NEB CUDA kernels built in for sm_75, 86, 89 and 120, with a PTX fallback for anything newer
  - every GPU is proved against the official reference code at start, and every share it finds is re-checked with
    that same code before it is sent
  - `neb-pool/2` stratum as the public pools speak it: 19-field jobs, `mining.get_model`, model deltas and model
    reuse, with a fallback to the repository's `neb-pool/1`
  - loads `neb-datasets.bin` and checks its BLAKE3; the start scripts and the HiveOS runner fetch it once by themselves
  - new options `--neb-datasets PATH`, `--neb-batch N`
- Windows now also mines a GPU coin besides Quantus: NEB works on Windows, Linux and HiveOS
- HiveOS flight sheet: hash algorithm `nebhash`, extra config `-a neb`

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
