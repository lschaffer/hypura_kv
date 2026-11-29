# Hypura Linux/Windows Port — Task Checklist

Ordered phases: audit → platform layer → Vulkan backend → profiler →
scheduler/compute → macOS removal → build verification → docs.
Do not start a phase until the previous phase's acceptance criteria pass.
**No source modifications before Task 0.2 (baseline commit).**

## Phase 0 — Audit & Baseline (prerequisites)

- [ ] **0.1 Restore tooling:** make `git` available in the build environment
      (install or provide a static binary). AC: `git --version` works inside
      the project directory and the repo's `.git` is intact.
- [ ] **0.2 FIRST IMPLEMENTATION TASK — Commit the current working state
      before any refactoring begins:** `git add -A && git commit -m
      "Baseline: pre-Vulkan-port snapshot (macOS/Metal, v0.2.0)".
      AC: `git status` is clean; `git log --oneline -1` shows the baseline
      commit; tag it `pre-vulkan-port` for a clean rollback point.
- [ ] **0.3 Restore `vendor/llama.cpp`:** fetch the agreed pinned
      ggml-org/llama.cpp revision (see PLAN §8 R1; decision required) into
      `vendor/llama.cpp` (submodule update if git works, else extract the
      release tarball and record the revision in
      `vendor/llama.cpp/.rev-hash`). AC: `vendor/llama.cpp/CMakeLists.txt`
      exists and `hypura-sys` build finds it.
- [ ] **0.4 Verify baseline builds conceptually:** run
      `cargo build -p hypura-sys` on Linux with Metal OFF temporarily only
      if needed to unblock (otherwise defer). Record which ggml/llama API
      symbols `ffi.rs` and `hypura_buft.c` rely on.
      AC: symbol list in `docs/verification/FFI_SYMBOLS.md`; any API drift
      from the pinned rev documented.
- [ ] **0.5 Capture behavior baseline:** save `--help` for all 11
      subcommands, endpoint list, sample JSON (`/api/tags`, `/api/version`,
      `/v1/models`), and `hardware_profile.json` schema to
      `docs/verification/BASELINE.md`. AC: file exists and is committed.

## Phase 1 — Platform abstraction layer (no Metal changes yet)

- [ ] **1.1 Create `platform` module** (`aligned_alloc`, `pread_exact`,
      `set_uncached`, `UncachedFile` handle) with `unix.rs`/`windows.rs`
      impls. AC: unit tests pass on Linux; zero direct uses of
      `posix_memalign`/`pread`/`F_NOCACHE` outside the module.
- [ ] **1.2 Windows correctness tests:** >2 GiB offset reads; sector-aligned
      uncached reads via `FILE_FLAG_NO_BUFFERING`. AC: tests pass on Windows
      (or gated `#[cfg(windows)]` tests added and CI-green later).

## Phase 2 — Vulkan backend via hypura-sys

- [ ] **2.1 `build.rs` CMake switch:** `GGML_METAL=OFF`, remove
      `GGML_METAL_EMBED_LIBRARY`, add `GGML_VULKAN=ON` +
      `GGML_VULKAN_SHADER_DEBUG_INFO=OFF`; keep CPU flags; keep aarch64
      ARM-arch tuning gated on `target_arch` only.
      AC: `cargo build -p hypura-sys` succeeds on Linux with Vulkan libs
      installed.
- [ ] **2.2 Link config:** remove Metal/Foundation/MetalKit/Accelerate/
      libc++ framework links; add Linux `-lvulkan` resolution and Windows
      `vulkan-1` (Vulkan SDK). AC: link succeeds on both OSes.
- [ ] **2.3 Bindings check:** `wrapper.h` pulls no ggml-metal headers;
      regenerated bindings contain Vulkan backend registry symbols and no
      Metal symbols. AC: `grep -i metal` in generated bindings → 0 hits.
- [ ] **2.4 `hypura_buft.c` port:** route allocation/I/O through platform
      helpers (or `#ifdef _WIN32` branches); keep the pool/callback API
      identical. AC: shim compiles on Linux and Windows; expert-pool unit
      smoke passes.
- [ ] **2.5 Vulkan smoke:** tiny GGUF runs via `hypura run` with GPU tiers on
      a Vulkan machine. AC: generation completes; placement log shows GPU
      tier used. (Perf parity is NOT a gate — see PLAN §8 R3.)

## Phase 3 — Profiler port

- [ ] **3.1 `cpu.rs`:** replace sysctl with sysinfo + feature detection
      (`is_x86_feature_detected!`, aarch64 cfg); P/E cores = total/0 off
      Apple (documented); keep INT8 fallback table keyed by brand.
      AC: no `sysctl` references; `hypura profile` reports sane CPU data on
      Linux.
- [ ] **3.2 `gpu.rs`:** registry match `VK`/`Vulkan`; replace Apple table
      with generic dGPU table + conservative fallback; add
      `GpuBackend::Vulkan`; keep `ggml_backend_dev_memory` capacity query.
      AC: `hypura profile` reports Vulkan GPU name + VRAM on Linux/Windows.
- [ ] **3.3 `memory.rs`:** replace `cfg!(target_os="macos")` with integrated-
      GPU/shared-memory heuristic (PLAN §3.3). AC: `is_unified` false on
      dGPU, true on iGPU/APU; unit tests for the heuristic.
- [ ] **3.4 `storage.rs`:** volume selection = models-dir volume (fallback
      `/` or `C:\`); uncached reads via platform helper (fadvise on Linux,
      NO_BUFFERING on Windows); drop APFS paths and Apple NVMe comment.
      AC: `hypura iobench` works on both OSes; no `F_NOCACHE`/APFS refs.
- [ ] **3.5 `mod.rs`/`types.rs`:** OS version via sysinfo; `machine_model`
      fallbacks; profile JSON version handling so stale profiles re-run.
      AC: profile save/load round-trip on both OSes.

## Phase 4 — Scheduler & compute port

- [ ] **4.1 `placement.rs`:** split-budget constraint for discrete GPUs
      (VRAM cap vs RAM cap), unified path preserved for `is_unified`;
      re-tune `GPU_RUNTIME_OVERHEAD`; remove `recommendedMaxWorkingSetSize`
      refs and Metal comments. AC: unit tests pass; `hypura estimate`
      produces sensible 3-tier plans on a dGPU.
- [ ] **4.2 `inference.rs`:** remove MTLResidencySet/Metal comments; confirm
      OOM-retry (batch=128) triggers on Vulkan allocation failure; keep
      mmap slack + 90% cap logic. AC: model exceeding VRAM runs via
      GPU+RAM spill without crashing.
- [ ] **4.3 `nvme_backend.rs`/`ffi.rs`:** all I/O through platform helpers.
      AC: no raw `pread`/`F_NOCACHE`/`posix_memalign` outside `platform`.
- [ ] **4.4 Server registry:** replace macOS TCC-dir skip with generic
      hidden-dir skip. AC: `hypura list` finds models in models-dir on
      Linux/Windows.

## Phase 5 — macOS removal sweep

- [ ] **5.1 Delete macOS artifacts:** `mac-app/`,
      `scripts/create_xcarchive.sh`, `scripts/package_dmg.sh`,
      `scripts/package_macos_app.sh`, `docs/MACOS_APP_AND_CLI_GUIDE.md`.
      AC: none of these paths exist.
- [ ] **5.2 Cargo.toml audit:** no macOS-only deps/targets/sections remain
      (add `windows-sys` if adopted in Phase 1). AC: `cargo build` clean.
- [ ] **5.3 Code/comment sweep:** `grep -riE
      "metal|macos|apple|sysctl|apfs|mtl|tcc|f_nocache"` over `src/`,
      `scripts/`, `docs/`, README → zero hits ("unified" reworded to
      "shared" per PLAN §7). AC: grep returns nothing.
- [ ] **5.4 Commit the port:** single logical commit(s) with clear messages
      after baseline tag remains intact. AC: `git log` shows baseline tag
      untouched; diff reviewable.

## Phase 6 — Build verification

- [ ] **6.1 Linux:** `cargo build --release` + `cargo test --workspace` +
      `cargo clippy` on x86_64 (aarch64 if available). AC: all green.
- [ ] **6.2 Windows:** same on MSVC x86_64 (VS Build Tools, LLVM, Vulkan
      SDK). AC: all green.
- [ ] **6.3 API contract tests:** automated tests covering all 9 endpoints
      (schema/status vs BASELINE.md). AC: tests pass on both OSes.
- [ ] **6.4 CLI contract:** `--help` snapshot diff vs baseline = identical.
      AC: zero diff.
- [ ] **6.5 Model mgmt e2e:** pull/list/ps/rm a small model on both OSes.
      AC: works.
- [ ] **6.6 CTX config:** `serve --context 8192` verified via `/api/show`
      and logs. AC: honored.
- [ ] **6.7 Spill e2e:** model between VRAM and VRAM+RAM completes with
      GPU+RAM placement; model > RAM engages NVMe streaming; headless box
      runs CPU+NVMe tiers. AC: all three scenarios pass.
- [ ] **6.8 Profiler/Bench/Estimate/Optimize regression pass** per PLAN §9
      items 8–9. AC: behave per baseline semantics.
- [ ] **6.9 (Optional) CI matrix:** GitHub Actions ubuntu/windows build+test.
      AC: green.

## Phase 7 — Documentation

- [ ] **7.1 README rewrite:** System requirements per OS — Linux: cmake ≥3.14,
      C++17 toolchain, libclang (bindgen), libvulkan-dev + Vulkan driver,
      pkg-config, optional glslc/glslangValidator; Windows: VS 2022 Build
      Tools (MSVC v143 + Windows SDK), CMake, LLVM (libclang), LunarG
      Vulkan SDK. `cargo build --release` instructions for both.
      AC: fresh-machine build succeeds following only the README.
- [ ] **7.2 Update remaining docs:** MEMORY_SIZING.md, IMPROVEMENTS_AND_
      ROADMAP.md, REAL_WORLD_TESTS.md, MODERN_MODELS_AND_OPENAI_INTERFACE.md
      — Vulkan/discrete-GPU terminology, remove Apple claims/benchmarks.
      AC: docs consistent with new architecture.
- [ ] **7.3 Document known limitations:** Linux fadvise advisory caching,
      WDDM VRAM reporting, driver caveats, perf-tuning follow-ups
      (PLAN §8). AC: limitations section merged.

## Open decisions requiring approval before/during implementation
1. Pinned llama.cpp revision to vendor (PLAN §8 R1).
2. Static GPU spec table vs measured benchmark (R10).
3. `O_DIRECT` optional path now vs later (R7).
4. Pre-generated Windows bindings fallback vs LLVM hard requirement (R6).
5. Keep or delete `start_*.sh` launch scripts (platform-neutral but
   shell-only; harmless on Linux, inert on Windows) — recommend keep.
