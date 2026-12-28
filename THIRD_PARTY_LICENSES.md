# Third-party licenses / notices

## Handy

Code in this repository is derived from [cjpais/Handy](https://github.com/cjpais/Handy)
(MIT License, Copyright (c) 2025 CJ Pais — see `LICENSE`), with the optional
TinyASR integration from [izzzzzi/Handy](https://github.com/izzzzzi/Handy) branch
`feature/tinyasr` (upstream PR cjpais/Handy#2701, also MIT for the Handy parts).

## TinyASR

- Engine crate and model packs: [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr)
  and [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)
  — **GNU General Public License v3.0 or later** (see `licenses-tinyasr-GPL-3.0.txt`
  and `src-tauri/silero_vad.onnx.gz`, which comes from the tinyasr models folder).
- The `ka-hy.tzf.gz` pack is licensed GPL-3.0-or-later; the release archive
  containing it includes the GPL license text.

Because this binary is built with the `tinyasr` feature enabled and ships/loads
TinyASR code, the combined build is distributed under **GPL-3.0-or-later**.
The Handy source remains MIT; the full source used to create the release binary
is this repository. TinyASR models are downloaded/redistributed with GPL-3.0
license files.

## Silero VAD

- [Silero VAD](https://github.com/snakers4/silero-vad) — MIT License.
  `src-tauri/resources/models/silero-vad-v6.2-F32.gguf` and
  `src-tauri/silero_vad.onnx.gz` contain Silero VAD weights.

## WebView2 Loader

- `WebView2Loader.dll` is part of Microsoft's WebView2 SDK redistributable,
  included as required by Tauri applications on Windows.
