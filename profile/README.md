<div align="center">

<img src="../assets/logo.png" alt="Pirbaba logo" width="160" />

# Pirbaba

**A programming language you can write in English, Bangla, or Banglish — 1:1:1.**

Fast as C. Memory-safe as Rust. Compiles as fast as Go.

[![Release](https://img.shields.io/github/v/release/Pirbaba-lang/pirbaba-lang?color=006a4e&label=release)](https://github.com/Pirbaba-lang/pirbaba-lang/releases)
[![Licence](https://img.shields.io/badge/licence-MIT-006a4e)](https://github.com/Pirbaba-lang/pirbaba-lang/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-2ee6a8)](#status)

</div>

---

## What is Pirbaba?

Pirbaba is a compiled, memory-safe systems language with one unusual promise:
**every keyword exists in three languages at once**. Write a program in English,
in Bangla (বাংলা), or in Banglish (Roman Bangla) — or mix them in the same file.
The compiler treats all three as the same language, 1:1:1.

```pirbaba
// English
fn fib(n: i64) -> i64 { if n < 2 { return n; } return fib(n - 1) + fib(n - 2); }
```

```pirbaba
// Banglish — same program, same compiler
kaj fib(n: songkhya) -> songkhya { jodi n < 2 { ferot n; } ferot fib(n - 1) + fib(n - 2); }
```

```pirbaba
// বাংলা — একই প্রোগ্রাম
কাজ ফিব(ন: সংখ্যা) -> সংখ্যা { যদি ন < ২ { ফেরত ন; } ফেরত ফিব(ন - ১) + ফিব(ন - ২); }
```

## Design goals

| Goal | Bar |
|---|---|
| **Speed** | As fast as C — measured against `gcc -O2` on every release |
| **Safety** | Memory-safe as Rust — ownership, moves, borrow checking, no GC |
| **Compile time** | As fast as Go — single binary, own assembler and ELF writer, no `as`/`ld` |
| **Language** | English = Bangla = Banglish, 1:1:1, in the same file |
| **Libraries** | Publish once as a reusable binary library; consumers never rebuild it |

The compiler is **self-hosting**: it compiles itself, and stage 2 and stage 3
produce byte-identical binaries. Every claim above is measured, not asserted —
benchmarks and test counts ship with each release.

## Repositories

| Repository | What it is |
|---|---|
| [**pirbaba-lang**](https://github.com/Pirbaba-lang/pirbaba-lang) | The compiler and standard library (`.prr`) |
| [**pirbaba-gui**](https://github.com/Pirbaba-lang/pirbaba-gui) | GUI library — declarative UI, Bangla shaping and IME, X11 + Wayland |
| [**pirbaba-ripgrep**](https://github.com/Pirbaba-lang/pirbaba-ripgrep) | ripgrep rebuilt in Pirbaba — the dogfooding proof |
| [**pirbaba-calculator**](https://github.com/Pirbaba-lang/pirbaba-calculator) | A desktop calculator written in Pirbaba |
| [**pirbaba-examples**](https://github.com/Pirbaba-lang/pirbaba-examples) | Example programs in English, Bangla and Banglish |
| [**language-pirbaba**](https://github.com/Pirbaba-lang/language-pirbaba) | Editor grammar and syntax support |

## Highlights

- **Single binary toolchain** — compiler, assembler and ELF writer in one
  executable; no external `as`, `ld` or libc required to build a program.
- **Generics, traits, dynamic dispatch**, closures, threads and stackless async.
- **Native TLS**, HTTP and JSON in the standard library.
- **Binary reusable libraries** — publish a library once; other projects link
  the prebuilt artifact instead of recompiling it.
- **SQLite and GUI** in the ecosystem, with Bangla text shaping (GSUB/GPOS)
  implemented in pure Pirbaba and verified against HarfBuzz.
- **LSP and VS Code support** for editing in any of the three languages.

## Status

Pirbaba is under active development and **not yet 1.0**. The current release
line is `0.11.x`; gaps are being closed before a 1.0 is declared — spec
ratification, run-verification on ARM64/Windows/macOS hardware, and per-benchmark
speed parity are the open gates. Linux x86_64 is the verified platform today.

Real programs are the proof method: ripgrep and a GUI calculator are built in
Pirbaba, every compiler problem they surface is logged with a minimal repro,
fixed, and covered by the test suite.

## Licence

MIT — see [LICENSE](https://github.com/Pirbaba-lang/pirbaba-lang/blob/main/LICENSE).

---

<div align="center">

*Pir* (পীর, the elder) + *Baba* (বাবা, father) — the elder daemon of compilers.

</div>
