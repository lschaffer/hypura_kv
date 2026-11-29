# Hypura Port Plan: macOS-only → Linux + Windows (Metal → Vulkan)

Version: 1.0 (planning deliverable — no code changes in this session)
Scope: Replace the Metal backend with Vulkan, remove all macOS-specific code,
build targets, docs and comments, and make `cargo build --release` work on
Linux and Windows — while keeping the HTTP API, CLI, and all features
byte-for-byte compatible with the current surface.

---

## 1. Goal and non-goals

**Goal.** Hypura runs identically (same CLI, same endpoints, same model
management, same tiering behavior) on Linux x86_64/aarch64 and Windows x86_64,
using a Vulkan GPU backend, with models larger than VRAM spilling into
system RAM (and NVMe) exactly as they do today on Apple unified memory.

**Non-goals (this phase).**
- No CUDA/ROCm backends (the `GpuBackend` enum keeps those variants).
- No new CLI flags, no API changes, no protocol changes.
- No performance tuning beyond what is required for correctness; a perf
  tuning pass is scheduled as follow-up work.

---

## 2. Key architectural insight driving the strategy

Hypura contains **zero direct Metal API calls**. All GPU compute is executed
by ggml (llama.cpp) through the `hypura-sys` FFI. Metal enters the system in
exactly two places:

1. **Build selection** — `hypura-sys/build.rs` compiles llama.cpp with
   `-DGGML_METAL=ON` and links the macOS frameworks.
2. **Device enumeration** — `profiler/gpu.rs` finds the Metal backend by
   matching the ggml registry name `"MTL"`/`"Metal"`.

Everything else Apple-specific is **capacity modeling** (VRAM budgets,
unified-memory constraints, overhead constants) and **OS plumbing**
(sysctl, F_NOCACHE, APFS paths, TCC directories).

Therefore the Vulkan migration is:
- flip CMake flags to `GGML_VULKAN=ON` / `GGML_METAL=OFF`,
- change the registry match string and the GPU spec/capacity model,
- replace OS plumbing with a small platform abstraction,
- re-tune scheduler constants for discrete-GPU (non-unified) topologies.

No Rust-side compute code needs to be rewritten.

---

## 3. Vulkan migration strategy

### 3.1 Abstraction layer choice

**Use llama.cpp's built-in `ggml-vulkan` backend, compiled through the
existing `hypura-sys` CMake pipeline.** Do NOT introduce a Rust Vulkan crate
(ash, wgpu, vulkano).

Rationale:
- Every tensor op Hypura runs is a ggml graph; a standalone Vulkan layer in
  Rust would have to re-implement matmul/attention kernels and would break
  llama.cpp model-loading compatibility (GGUF, KV cache, sampling).
- `ggml-vulkan` is mature, maintained upstream, supports Linux and Windows,
  and plugs into the same `ggml_backend_reg` registry the code already uses.
- Hypura's custom buffer types (`hypura_buft.c`) and the tiering scheduler
  are backend-agnostic by design; they work with Vulkan unchanged.

### 3.2 How Metal gets replaced (concrete changes)

| Area | Today (Metal) | After (Vulkan) |
|---|---|---|
| `hypura-sys/build.rs` CMake | `GGML_METAL=ON`, `GGML_METAL_EMBED_LIBRARY=ON` | `GGML_METAL=OFF`, `GGML_VULKAN=ON`, `GGML_VULKAN_SHADER_DEBUG_INFO=OFF` |
| Link config | frameworks `Metal, Foundation, MetalKit, Accelerate`, libc++ | Linux: `-lvulkan` (system loader via `libvulkan-dev` or LunarG SDK, resolved via pkg-config/cmake); Windows MSVC: `vulkan-1.lib` from the Vulkan SDK |
| `profiler/gpu.rs` registry match | `"MTL"` / `"Metal"` | `"VK"` / `"Vulkan"` |
| GPU spec table | hardcoded M1–M5 bandwidth/TFLOPS | generic table for common dGPUs (NVIDIA RTX 30/40/50, AMD RDNA2/3, Intel Arc) + conservative fallback (keep the existing fallback values as last resort) |
| `GpuBackend` enum | `Metal` always | new `Vulkan` variant (serde: bump/alias so old cached profiles fail cleanly and re-profile) |
| VRAM capacity source | `ggml_backend_dev_memory` (works for Vulkan as-is) | unchanged call, new interpretation (device-local heap) |
| OOM retry (`inference.rs`) | "Metal command buffer OOM" → retry batch=128 | same retry mechanism; trigger is now ggml/Vulkan allocation failure — mechanism identical, comments/labels updated |
| `placement.rs` constants | `GPU_RUNTIME_OVERHEAD=3.8 GiB` (Metal-tuned), `recommendedMaxWorkingSetSize` refs | re-tuned constant for Vulkan runtime overhead; VRAM from `ggml_backend_dev_memory` |

ggml-vulkan ships precompiled SPIR-V shaders in-tree, so `glslc`/`shaderc`
is only needed if shaders must be regenerated; the build still requires
Vulkan headers + loader (Vulkan SDK on Windows, `libvulkan-dev` on Linux).

### 3.3 Shared GPU memory / spilling into system RAM

Hypura already solves "model > fast tier" with its tier engine: the LP
scheduler assigns tensor ranges to **GPU buffers** (backend device buffers),
**RAM buffers** (CPU backend buffer type), and **NVMe buffers** (the custom
`hypura_buft` buffer type with load callbacks). ggml executes each op on the
backend that owns the tensor's buffer, and llama.cpp's split/offload
machinery synchronizes weights across backends (the same mechanism behind
partial GPU offload / `n_gpu_layers`). The port preserves this and extends
it to two topologies:

1. **Integrated GPUs / shared memory** (Linux APUs and iGPUs, where Vulkan
   device-local memory is a carve-out of system RAM): `is_unified = true`
   path is **preserved as-is** — combined GPU+RAM budget, current placement
   constraints apply unchanged.
2. **Discrete GPUs** (the new case): the unified constraint is replaced by a
   **split budget** — GPU tier capped at `VRAM − GPU_RUNTIME_OVERHEAD`
   (from `ggml_backend_dev_memory`), RAM tier capped at
   `free RAM − OS_OVERHEAD − KV/runtime reserve`, NVMe tier unbounded.
   Tensors that do not fit VRAM are placed in the RAM tier (CPU-executed,
   with Vulkan layers keeping the hot front of the model on GPU) and, when
   RAM is also insufficient, in the NVMe tier via the existing streaming
   engine. **This is the "model larger than VRAM spills into system RAM"
   requirement — implemented by the existing tiering engine under a new
   capacity constraint, gated on `MemoryProfile::is_unified`.**
3. **No GPU at all**: `profile_gpu()` returns `None` and the scheduler runs
   CPU+NVMe tiers only — existing behavior, now reachable on headless
   Linux/Windows boxes (good for CI smoke tests).

`is_unified` detection (replacing the macOS cfg): `true` when the Vulkan
device is integrated (device type from the registry/driver description) or
when reported device memory ≈ system RAM; `false` for discrete GPUs. The
field, JSON schema and downstream logic are unchanged.

### 3.4 Platform abstraction for OS plumbing

New small module `hypura-sys/src/platform/` (or in `hypura::io`), with
`unix.rs` and `windows.rs` behind `cfg`:

- `aligned_alloc(size, align)` — `posix_memalign` (Unix) / `_aligned_malloc` (Windows, `_aligned_free` on drop)
- `pread_exact(fd, buf, offset)` — `pread64` (Linux/macOS) / `_pread` with 64-bit-safe offsets, or `ReadFile` + `OVERLAPPED` (Windows)
- `set_uncached(fd)` — `F_NOCACHE` is macOS-only and disappears; Linux uses `posix_fadvise(POSIX_FADV_DONTNEED)` (advisory; `O_DIRECT` optional follow-up); Windows uses `FILE_FLAG_NO_BUFFERING` (requires sector-aligned offsets/sizes — handled inside the wrapper)

All direct uses of `posix_memalign`, `pread`, `F_NOCACHE`, and `AsRawFd`
outside this module are removed (`hypura_buft.c`, `nvme_backend.rs`,
`storage.rs` call the helpers; the C shim gets `#ifdef _WIN32` branches).
This may add one dependency: `windows-sys` (file/alignment APIs). `libc`
is kept.

---

## 4. Subsystem-by-subsystem migration

### 4.1 `hypura-sys/build.rs`
- CMake flags per §3.2; keep `GGML_CPU=ON`, `GGML_CPU_REPACK=OFF`, BLAS/OPENMP/NATIVE off.
- Keep `GGML_CPU_ARM_ARCH` tuning for `aarch64` (Linux ARM servers benefit identically); add x86_64 note: `GGML_NATIVE=OFF` stays for portable release binaries.
- Remove framework links; add per-OS Vulkan linking (`cfg(target_os)` in build script is fine — it's build-time selection, not a macOS code path).
- Keep bindgen pipeline (`wrapper.h` → `llama.h`, `ggml*.h`, `gguf.h`, `hypura_buft.h`); verify no `ggml-metal.h` sneaks into bindings.

### 4.2 `profiler/`
- **cpu.rs**: drop `sysctlbyname`. CPU brand + core count via `sysinfo` (cross-platform). P/E cores: not detectable generically → `cores_performance = total`, `cores_efficiency = 0` (documented); keep INT8 estimate table as fallback keyed by brand string; `has_neon` via aarch64 cfg; `has_avx2`/`has_avx512` via `is_x86_feature_detected!`; `has_amx` stays in the schema but is `false` off-Apple (keep field for JSON compatibility).
- **gpu.rs**: per §3.2; keep the `ggml_backend_dev_memory` capacity query.
- **memory.rs**: memcpy benchmark unchanged; `is_unified` per §3.3.
- **storage.rs**: benchmark the volume containing the models dir (fallback: `/` on Linux, `C:\` on Windows) instead of APFS paths; uncached reads via platform helper; `StorageType` detection stays heuristic (`NvmePcie` default for NVMe, keep `Sata`/`Unknown` variants).
- **mod.rs/types.rs**: OS version via `sysinfo::System::long_os_version()` (removes `kern.osproductversion`); `machine_model` populated from `/proc/device-tree/model` (ARM Linux) or DMI where available, else "Generic"; `GpuBackend::Vulkan` added; cached-profile staleness/version handling updated so an old macOS JSON re-profiles instead of erroring.

### 4.3 `scheduler/placement.rs`
- Split-budget constraint for discrete GPUs (§3.3); unified path preserved for `is_unified`.
- Re-tune `GPU_RUNTIME_OVERHEAD` (start at 1.0–1.5 GiB for Vulkan; calibrate during verification); remove all `recommendedMaxWorkingSetSize` references and Metal comments; keep LP objective and 2.0× GPU preference; keep expert-buffer caps (they guard Vulkan OOM equally well).

### 4.4 `compute/` (`inference.rs`, `nvme_backend.rs`, `ffi.rs`, `hypura_buft.c`)
- I/O primitives → platform helpers (§3.4); `_WIN32` branches in the C shim.
- `inference.rs`: keep 512 MiB mmap slack heuristic (memmap2 is cross-platform), 90% memory cap, OOM retry; reword Metal/MTLResidencySet comments to Vulkan terms; verify retry trigger fires on Vulkan allocation failure.
- `ffi.rs`: no Metal symbols expected; verify bindings after re-vendoring llama.cpp.

### 4.5 `server/`
- No route/handler changes. Model registry: replace the macOS TCC-directory skip with the generic hidden-directory skip (behavior on Linux/Windows identical by construction).

### 4.6 CLI (`main.rs`)
- **Zero changes.** Same subcommands, flags, defaults, help text (only platform wording inside `--help` strings, if any, is updated without changing flag structure).

---

## 5. Feature preservation matrix

| Feature | Where | Port action |
|---|---|---|
| Ollama API: `/api/generate`, `/api/chat`, `/api/tags`, `/api/version`, `/api/ps`, `/api/show` | `server/` | none (contract tests added) |
| OpenAI API: `/v1/models`, `/v1/chat/completions`, `/v1/completions` | `server/` | none (contract tests added) |
| CTX size config (`Serve --context`, default 4096) | `main.rs`, server | none |
| Model management: `Pull`, `List`, `Rm`, registry, `Ps` | `model/`, server | TCC-dir skip → generic hidden-dir skip |
| Idle model unloading, `--idle-timeout`, `--kv-quant` | server | none |
| Profiling: `Profile`, `Iobench`, hardware cache (30-day) | `profiler/` | detection rewritten (§4.2), output schema compatible |
| Estimate, Bench (`--baseline` guard, `--force`) | scheduler/CLI | logic unchanged; capacity model per §3.3 |
| Inspect, Optimize (MoE expert layout) | CLI/model | none |
| Three inference modes (full-resident / expert-streaming / dense FFN-streaming) | compute/ | backend swap only |
| Read-only NVMe I/O path (no SSD writes) | nvme_backend | primitives swapped, semantics identical |

Clients (Ollama/OpenAI SDKs, launch scripts) keep working unchanged: same
paths, same JSON, same CLI.

---

## 6. Build strategy

**Linux (x86_64 + aarch64):** `cargo build --release` after installing:
`build-essential` or clang, `cmake` (≥3.14), `libclang-dev` (bindgen),
`libvulkan-dev` + a Vulkan driver (Mesa RADV / NVIDIA / Intel ANV),
`pkg-config`; optional `glslangValidator`/`glslc` only for shader regeneration.
CI: `ubuntu-latest` (both arches via cross/QEMU optional).

**Windows (x86_64, MSVC):** `cargo build --release` after installing:
Visual Studio 2022 Build Tools (MSVC v143 + Windows SDK), CMake, LLVM (for
bindgen's libclang), and the LunarG Vulkan SDK. `vulkan-1.lib` is resolved
from the SDK; the Vulkan runtime/driver ships with GPU drivers.

Both: `vendor/llama.cpp` must be restored first (see Risks R1). README gets a
"System requirements" section per-OS and per-OS build instructions.

---

## 7. macOS removal checklist

- [ ] `build.rs`: Metal CMake flags + framework links (§4.1)
- [ ] `profiler/*`: sysctl, Apple spec tables, `cfg!(target_os="macos")` (§4.2)
- [ ] `placement.rs`/`inference.rs`: Metal constants/comments, MTLResidencySet, `recommendedMaxWorkingSetSize` (§4.3–4.4)
- [ ] `storage.rs`: APFS paths, `F_NOCACHE` (§4.2)
- [ ] server registry TCC logic (§4.5)
- [ ] Repo artifacts: delete `mac-app/`, `scripts/create_xcarchive.sh`, `scripts/package_dmg.sh`, `scripts/package_macos_app.sh`, `docs/MACOS_APP_AND_CLI_GUIDE.md`
- [ ] README + remaining docs: rewrite Apple Silicon claims as Vulkan/discrete-GPU guidance; reword "unified memory" to "shared memory (integrated GPU)" where the concept legitimately survives on Linux iGPUs
- [ ] Cargo.toml audit: no macOS-only deps/targets remain
- [ ] Final sweep: `grep -riE "metal|macos|apple|sysctl|apfs|mtl|tcc|f_nocache|xcarchive|\.app|dmg" src/ scripts/ docs/ README.md` returns zero hits (whitelisted: historical notes in git history only)

---

## 8. Risks, unknowns, and decisions needing confirmation

- **R1 — vendor/llama.cpp is empty** and `git` is absent in this environment. The original pinned submodule revision is unknown (no `git` metadata available to read it). **Decision needed:** which ggml-org/llama.cpp revision to vendor (recommend: latest stable release tag at implementation time — mature Vulkan backend, precompiled SPIR-V in-tree). Mitigation: after fetching, run bindgen and fix any API drift in `build.rs`/`hypura_buft.c`/`wrapper.h`. `patches/` is empty, so no patch series to reapply — confirm none was intended.
- **R2 — API drift between the original vendored rev and the chosen one** (buffer-type API used by `hypura_buft.c`, `llama.h` symbols used by `ffi.rs`). Mitigation: early Phase-0 build gate; keep the shim's API usage minimal and centralize adaptations in the shim.
- **R3 — Vulkan perf vs Metal** for expert-streaming (host↔device copy semantics differ; Apple unified memory avoided some copies that discrete GPUs pay). Risk of tok/s regression on MoE streaming. Mitigation: benchmark gate early in Phase 2 (Acceptable = streaming works; parity is a follow-up tuning task, not a blocker).
- **R4 — driver variance** (RADV/NVIDIA/Intel + Windows drivers) and **WDDM VRAM oversubscription** on Windows making "free VRAM" fuzzy. Mitigation: conservative budgets in placement; document per-driver caveats.
- **R5 — Windows I/O**: `FILE_FLAG_NO_BUFFERING` requires sector alignment (handled in the platform wrapper); `_pread` offset width must be 64-bit-safe. Mitigation: unit tests with >2 GiB offsets.
- **R6 — bindgen/libclang on Windows** adds install friction. **Decision needed:** also check in pre-generated bindings as a fallback, or document LLVM as a hard requirement (recommend: hard requirement, keep build simple).
- **R7 — Linux cache bypass is advisory** (`posix_fadvise`), so NVMe benchmarks may over-report if page cache is warm. **Decision needed:** accept fadvise (simple) vs add `O_DIRECT` path (aligned, complex). Recommend: fadvise now, `O_DIRECT` as optional flag later.
- **R8 — P/E core detection** does not generalize off-Apple; profile field semantics change (documented above). Confirm acceptable.
- **R9 — good_lp/HiGHS on Windows**: expected to build (bundled C), but verify early in Phase 6.
- **R10 — GPU spec table accuracy** for Linux GPUs: static tables go stale. **Decision needed:** static table + fallback (simple, matches current design) vs measured microbenchmark. Recommend: static table now, measured bench as roadmap item.

---

## 9. Verification strategy (proving behavior is unchanged)

1. **Baseline capture (before any code change):** save `--help` output of every subcommand, the route table (9 endpoints), sample JSON of `/api/tags`, `/api/version`, `/v1/models`, and the `hardware_profile.json` schema into `docs/verification/BASELINE.md` (schema, not macOS values).
2. **Build gates:** `cargo build --release` green on Linux x86_64 and Windows x86_64; `cargo clippy --workspace` clean; `cargo test --workspace` green.
3. **API contract tests (new, in `tests/`):** spin up `serve` with a tiny test GGUF; assert every endpoint returns the baseline schema/status codes; chat/completions asserted structurally (determinism is not guaranteed across backends).
4. **CLI contract:** diff `--help` snapshots against baseline — must be identical.
5. **Model management e2e:** `pull` a small model, `list`, `ps`, `rm` — on both OSes.
6. **CTX config:** serve with `--context 8192`, verify via `/api/show` + server logs.
7. **Tier/spill e2e:** run a model sized between VRAM and VRAM+RAM → verify placement log shows GPU+RAM split and generation completes (spill requirement). Run a model larger than RAM → NVMe streaming mode engages. No-GPU machine → CPU+NVMe tiers still work.
8. **Profiler e2e:** `profile` + `iobench` produce sane values on both OSes; cached profile round-trips.
9. **Regression gates:** `Bench --baseline` guard, `Estimate`, `Optimize` behave per baseline semantics.
10. **Optional CI:** GitHub Actions matrix (ubuntu ×2 arches, windows) to keep both builds green.

Exit criteria: all gates green on both OSes; grep sweep clean; docs updated;
no changes to clap definitions or axum routes anywhere in the diff.
