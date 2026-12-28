# Windows x64 build notes (TinyASR enabled, CPU-only transcribe-cpp)

This fork was built and verified on Windows 11 x64 without administrator rights.
The upstream `feature/tinyasr` branch targets macOS/Linux toolchains; these notes
record the local changes needed for a MinGW-w64 (GNU) Windows build.

## Toolchain used (all user-level, no admin)

- Rust stable `1.101.0`, host `x86_64-pc-windows-gnu` (`rustup-init --no-modify-path
  --profile minimal --default-host x86_64-pc-windows-gnu`)
- MinGW-w64 / winlibs GCC 16.2.0 (UCRT, posix threads, SEH)
- CMake 4.5.2 (portable zip)
- Bun 1.5.0 (portable zip)
- Node.js is not required for the build; Bun runs `tsc` and Vite.

## Source changes in this repository

1. `src-tauri/Cargo.toml` — Windows x86_64 target uses static, CPU-only
   `transcribe-cpp`:
   ```toml
   [target.'cfg(all(windows, target_arch = "x86_64"))'.dependencies]
   transcribe-cpp = { version = "0.6.0", default-features = false }
   ```
   (upstream: `features = ["dynamic-backends", "vulkan"]`)
2. `src-tauri/tauri.windows.conf.json` — removed the `transcribe-libs` resource
   map (a shared-posture build ships DLLs there; this static build has none).
3. `src-tauri/Cargo.lock` — `tauri-build` updated from 2.6.3 to 2.8.1.
   Cargo 1.101 uses `target/<profile>/build/<pkg>/<hash>/out`; tauri-build 2.6.3
   miscalculates `target_dir` for that layout and fails with
   `resource path ...` / `os error 3`. 2.8.1 has `target_dir_from_out_dir`.
4. `src-tauri/silero_vad.onnx.gz` — TinyASR's Silero VAD ONNX (pinned to tinyasr
   commit `fe093cb214523821999dc66caca0a5ba0d87c07e`, SHA-256
   `4f4fd094f7d05a852d037c5c190c91fd2c0b87047f4f788da63ad7322e7fbc13`). It is
   embedded in the executable by `src-tauri/src/engine_supervisor/worker/tinyasr.rs`.

## Build steps

```powershell
# Make MinGW discoverable for CMake, cc, windres and the GNU linker:
#   add <mingw>\bin, <cmake>\bin, <bun>, %USERPROFILE%\.cargo\bin to PATH
set CMAKE_GENERATOR=MinGW Makefiles
set RUSTFLAGS=-C link-arg=-lstdc++
bun install
bun run build
bun run tauri build --no-bundle --features tinyasr
```

`bun run tauri build` sets the `custom-protocol` feature (embedded frontend
assets). Running plain `cargo build --release` instead compiles with `cfg(dev)`
and makes the app expect the Vite dev server on `localhost:1420`.

### MinGW gotchas

- `embed-resource` (used by `tauri-winres`) looks for `windres`, and on the
  `*-pc-windows-gnu` target the `x86_64-w64-mingw32-windres` / `-ar` names.
  Winlibs ships `windres.exe` / `ar.exe`; copy them to the prefixed names:
  ```sh
  cp windres.exe x86_64-w64-mingw32-windres.exe
  cp ar.exe      x86_64-w64-mingw32-ar.exe
  ```
- CMake's MinGW build installs the ggml archives without the `lib` prefix
  (`ggml.a`, `ggml-cpu.a`, `ggml-base.a`) while `transcribe-cpp-sys`'s link
  manifest asks rustc for `-l static=ggml`, `-l static=ggml-cpu`,
  `-l static=ggml-base`. On a clean build the first run stops at
  `error: could not find native static library 'ggml'` **after** CMake has
  installed the archives under
  `src-tauri/target/release/build/transcribe-cpp-sys/*/out/lib/`. Copy them once:
  ```sh
  cd src-tauri/target/release/build/transcribe-cpp-sys/*/out/lib
  cp ggml.a      libggml.a
  cp ggml-cpu.a  libggml-cpu.a
  cp ggml-base.a libggml-base.a
  ```
  then re-run `bun run tauri build --no-bundle --features tinyasr`.
  (If cargo reruns the sys build script, repeat the copy.)
- MinGW runtime DLLs (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`,
  `libwinpthread-1.dll`) and `WebView2Loader.dll` must sit next to `handy.exe`
  in a distributed build. The release zip in this repository includes them.

## Runtime behaviour verified

- TinyASR packs appear in `Settings -> Models` (38 packs; `tinyasr-ka-hy` is
  35 MB, supports `ka` + `hy`, streaming + language detection).
- `ka-hy.tzf.gz` is downloaded from the pinned tinyasr URL and verified by SHA-256
  (`28977ea8f4dae34968e1bc8f717dc8c34773fdbad97e5991c4fa369e22e5d73b`).
- Headless reference run:
  `handy.exe --transcribe-file <16k-mono.wav> --model tinyasr-ka-hy --json`
  → `~0.67 s` for `7.32 s` audio (`~10.9×` real time, CPU), language auto-detected
  as `ka`; GUI run logged `1.11 s` for `7.07 s` audio (`6.38×` real time) and
  pasted the result successfully.
- This build reports only the CPU compute device (no Vulkan). That is intentional:
  the TinyASR engine is CPU-only and the build avoids the Vulkan SDK/admin
  requirement. Official Handy remains the GPU/Vulkan option for other models.
