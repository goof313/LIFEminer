## LIFEminer v0.9.12: NEB added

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

### Fixed in 0.9.12 - the wild pointer in the scan kernel
The kernel walks a layer's input sources with an unbounded loop: `while (q >= at + nout[src[s]]) s++;` over a
two-element `src` array. For a correct plan it stops at the last source, but if the plan in constant memory is ever
not what the host uploaded, `s` reads past that array, indexes the layer tables with whatever it finds, and builds a
pointer at an arbitrary distance - which is exactly the `an illegal memory access` seen on a six-GPU rig: a wild
distance, sometimes inside the 64 KB of slack and usually not, arriving within a second of a job or model change.
The loop is now bounded by the source count. For a valid plan this is bit-identical, confirmed by running the kernel
on the CPU against the reference over 600 attempts across both slots; otherwise it clamps instead of forming the
pointer, and reports the clamp so the miner logs it and drops that attempt's shares rather than faulting.

### Also in 0.9.12 - `--neb-ptx`, to test our own kernel compilation
LIFEminer compiles the NEB kernels itself (NVRTC, then `ptxas -O3`) and embeds the result, so that no CUDA toolkit is
needed on the rig. `--neb-ptx` makes the driver compile the same kernels from PTX instead. If a rig faults with our
cubin but runs with `--neb-ptx`, the fault is in our compilation rather than in the kernel source, which the CPU run
under AddressSanitizer has already cleared.

### Still in 0.9.12 - slack on every device buffer
Each device buffer was sized to the exact byte the kernel needs, with no slack at all, so a single byte of overrun
anywhere is an illegal access. Every buffer now carries 64 KB of slack, about a megabyte of VRAM per GPU in total.
The NEB kernel was run on the CPU against the real dataset under AddressSanitizer - 6,000 attempts across both model
slots, one block per launch, every buffer exactly sized - with no out-of-bounds access and digests matching the
reference exactly, so the kernel's own arithmetic is sound and a small overrun is what the slack is there to absorb.

### Changed in 0.9.9 - 64 attempts per launch by default
The scan kernel faults with `an illegal memory access` on a six-GPU rig when 512 attempts are launched at once, while
the same kernel is exact at 8. Until the cause is found the default is **64 attempts per launch**, which still fills
every supported card (26 KB of shared memory per block allows two blocks per SM, so 64 blocks saturate up to 32 SMs).
`--neb-launch N` raises or lowers it.

A fault of this kind latches on the device - even `cuCtxCreate` returns it afterwards - so rebuilding the context
cannot clear it. A card that faults is now stopped at once instead of being retried twelve times, and when every card
has stopped the miner exits so the rig's watchdog restarts it, which is the only thing that does clear it.

### Fixed in 0.9.8 - pearlhash.io and other strict v2 pools
* **A pool message can no longer crash the miner.** On `neb-eu-1.pearlhash.io:10001` a job field arrives as a string
  where LIFEminer read a number, and the uncaught JSON error terminated the process. Every numeric job field now
  accepts a JSON number, a decimal string or a hex string, and any message LIFEminer cannot read is logged and skipped
  instead of ending the run.
* **No more work on a block that is gone.** When a new job needs model weights LIFEminer does not hold yet, mining
  pauses until they arrive rather than carrying on with the previous block's job, as the protocol asks.

### New in 0.9.7 - reproducing a GPU fault without a pool
`--neb-stress N` runs for N seconds exactly what mining runs - both model slots scanned over the batch, then the
combined ticket - on models generated by the reference code, with no pool connection at all. It reports the attempts
survived and the rate per GPU, and stops at the first fault with the nonce and slot. That separates a fault in the
launch pattern from anything a pool sends. A failed model upload now also counts towards the retry and rebuild path
instead of looping once a second forever.

### Known issue being worked on - `an illegal memory access` on some rigs
On a six-GPU rig (RTX A400 + CMP 30HX/40HX, driver CUDA 13.0) the scan kernel faults with
`an illegal memory access was encountered` within seconds to a minute of mining, on every card, while the startup
selftest - the same kernel over 8 attempts - passes on all of them. The scratch arithmetic has been checked against
the reference layout and is exact, so the difference under investigation is the launch size.
`--neb-launch N` sets the attempts per kernel launch (1-512, default 512): **try `--neb-launch 64`** if a card faults.
A card that keeps faulting now halves its own launch size at every context rebuild, down to 8, so a rig settles on a
size that works instead of stopping.

### Fixed in 0.9.5 - a faulting GPU names its error and backs off
* 0.9.4 reported the CUDA error for a failed *launch*, but a kernel that faults while running is reported by
  `cuCtxSynchronize`, which was still logged as a bare failure. Every CUDA call in the mining path now names its
  error, and each scan and combine launch is checked on the spot, so the log says exactly which launch faulted and
  with what slot, nonce, block count and buffer geometry.
* A card that keeps faulting now **halves its own batch** (down to 512 attempts per iteration) at each context
  rebuild, so a rig that cannot sustain the full batch settles itself instead of waiting for a new build.
* Weights pushed by a pool are checked to be real 4-bit values; a blob that decodes to the right length but holds
  something else is refused with the count and the first offending value, rather than being mined silently.

### Fixed in 0.9.4 - a GPU fault no longer ends the run
* A kernel error now reports the **CUDA error itself**, with the stage, slot, nonce and launch shape, instead of the
  bare "kernel failed".
* A GPU that faults is retried, and after three failures in a row its context is destroyed and rebuilt from scratch
  (modules, buffers, datasets and the startup selftest) rather than being abandoned. Only after twelve consecutive
  failures is a card given up.
* The speed line no longer repeats the last good hashrate of a GPU that has stopped: a stopped card reads `0.00 H/s
  (stopped)`, and if every card has stopped the miner exits so the rig's watchdog restarts it, instead of idling
  while reporting a hashrate it is not producing.
* `--neb-batch N` lowers the attempts per launch (shorter kernels, lower duty cycle) if a card faults under load.

### Fixed in 0.9.3 - LuckyPool now works
LuckyPool (`*.lproute.com:3370`) speaks the repository's `neb-pool/1` with its own shape, and LIFEminer now matches it:
* the job names its models in `weights_hashes` and `slots`, and its block target in `target`, instead of a `model` field;
* the pool **pushes** the weights with `mining.set_model` and does not support `mining.get_model`, so LIFEminer takes the
  pushed weights, stops asking once a pool says the request is not supported, and reads the parts of the push by shape
  so their order does not matter;
* the weights may be hex or base64, packed two per byte or one signed byte per weight - all four forms are accepted;
* the extranonce comes from the `mining.subscribe` reply rather than the job;
* if the pool refuses a submit with numeric `time` and `nonce`, that share is resent at once with both as hex strings
  and every later submit uses that form.

### Fixed in 0.9.1
* **Pools that send no model with the job.** Some pools (LuckyPool among them) speak the repository's `neb-pool/1`
  and send jobs that carry no model field at all; LIFEminer treated those as bad jobs and mined nothing. It now holds
  the job and asks the pool for each slot's weights (`mining.get_model`, retried with a numeric slot if the pool wants
  one), accepts a pushed `mining.set_model`, and starts as soon as every slot's weights are in and hash-checked.
* If a job still arrives without a model, the log now names the fields that job did contain, which makes an unknown
  pool dialect easy to report.

### Fixed in 0.9.1
NEB's share comparison is **inclusive**: an attempt is a share when its combined ticket is *at most* the target.
0.9.0 compared strictly, so the startup selftest rejected every GPU with "combined ticket mismatch (5 reported,
4 expected)" and NEB would not start. The kernels themselves were correct - every GPU matched the reference digests
exactly. **Use 0.9.12; 0.9.0 is superseded.**

### HiveOS flight sheet for NEB
| Field | Value |
|---|---|
| Miner name | `lifeminer` |
| Installation URL | `https://github.com/goof313/LIFEminer/raw/main/releases/v0.9.12/lifeminer-0.9.12.tar.gz` |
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
