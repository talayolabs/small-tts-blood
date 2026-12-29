# small-tts-blood

English text-to-speech in [Blood](https://blood-lang.org), migrated from [rockyfellr/small-tts](https://github.com/rockyfellr/small-tts) and tuned for a minimal native executable.

- **~121 KiB native binary** (`124,320` bytes on Linux x86-64 with `--release --opt z --lto full`), including all 15,178 neural network weights, dictionary, spelling rules, FFT, and vocoder.
- **Zero external dependencies** — dynamically linked only to `libc.so.6` (no `libm`, no external packages, no runtime files).
- **Offline, same CLI and WAV output** as `rockyfellr/small-tts` (16 kHz mono signed 16-bit LE PCM; >98.5% bit-exact sample match, max diff ≤ 2 LSBs).

## Build

Requires [Blood](https://blood-lang.org) (`v0.0.26`) and Clang 16+ (`clang-18` + `lld-18` on Ubuntu 22.04 via `BLOOD_CC=clang-18`).

```sh
blood build --release --opt z --lto full -o small-tts
```

## Usage

```sh
echo 'The rain has stopped, and the sun is coming out again.' | ./small-tts
```

Writes `voice.wav` and prints its name. If `voice.wav` already exists, writes `voice1.wav`, `voice2.wav`, and so on without overwriting. Run `./small-tts` interactively to type a line, or `./small-tts < story.txt` to read a file.

## Test and Lint

```sh
blood check
blood lint
blood test
```

## Size Optimizations

- Weights stay ANS-compressed (`10,268` bytes) in `.rodata` and unpack on demand into flat `Vec<f64>` buffers.
- Dictionary (`4,006` bytes) and spelling rules (`480` bytes) use direct scans over static packed byte tables instead of `std.Map` / hashing.
- Synthesis operates on raw ASCII bytes (`speak_bytes`) and formats output filenames directly without pulling in `std.text` UTF-8 validation or decimal formatting tables.
- Compact `@inline(never)` IEEE-754 `exp2`/`ln`/`sin` polynomials replace `std.f64` trig/exp range-reduction tables while keeping <1e-13 accuracy.
- Built with `--release --opt z --lto full` and `@inline(never)` on large synthesis stages to prevent code duplication.

## Credits

Migrated from [rockyfellr/small-tts](https://github.com/rockyfellr/small-tts), based on Vox Lilt and adapted from the HTS Working Group's [CMU ARCTIC SLT 1.05](https://hts-engine.sourceforge.net/) voice ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)). See [HTS-COPYING.txt](HTS-COPYING.txt) for credits and terms.
