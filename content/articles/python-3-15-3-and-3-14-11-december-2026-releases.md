---
title: "Python 3.15.3 and 3.14.11: December Maintenance Releases Worth Installing"
summary: "Released on 8 December 2026, Python 3.15.3 and 3.14.11 are maintenance releases with hundreds of fixes each — and a good moment to look at what the 3.15 and 3.14 lines already offer, from lazy imports to free-threaded Python."
date: "2026-12-21"
category: "software-news"
tags:
  - "Python"
  - "Python 3.15"
  - "Python 3.14"
  - "Programming"
  - "Release"
sourceName: "Python.org — Python 3.15.3 and 3.14.11 release pages"
sourceUrl: "https://www.python.org/downloads/release/python-3153/"
---

## Two maintenance releases, one date

The Python release team shipped two maintenance releases on 8 December 2026: **Python 3.15.3** and **Python 3.14.11**. Maintenance releases add no new features — they collect bug fixes, build improvements and documentation changes — but they are the builds most students and developers should actually be running.

- **Python 3.15.3** is the third maintenance release of the 3.15 series, with around 423 bug fixes, build improvements and documentation changes from 169 contributors since 3.15.2.
- **Python 3.14.11** is the eleventh maintenance release of the 3.14 series, with around 362 changes from 155 contributors since 3.14.10.

Both are free and open source, and installers and source tarballs are available from python.org.

## What the 3.15 series brings

If you are still on an older Python, 3.15 is the current line, and its headline features — listed on the official release page — are worth knowing:

- **Explicit lazy imports (PEP 810)** for faster startup times.
- **New built-in types**: `frozendict` (PEP 814) and `sentinel` (PEP 661).
- **UTF-8 is now the default encoding** (PEP 686).
- **Unpacking in comprehensions** (PEP 798) and **typed extra items in TypedDict** (PEP 728).
- **Tachyon (PEP 799)**, a high-frequency statistical sampling profiler, with a dedicated profiling package.
- **A significantly upgraded experimental JIT compiler**, with a 7–8% geometric mean performance improvement on x86-64 Linux over the standard interpreter, and an 11–12% speedup on AArch64 macOS over the tail-calling interpreter.
- **Frame pointers enabled by default** (PEP 831) for improved system-level observability.
- The official macOS binaries now install free-threading support by default, and the official Windows 64-bit binaries now use the tail-calling interpreter.

## What the 3.14 series brings

Python 3.14, released in October 2025, remains fully supported, and 3.14.11 keeps that line stable. Its headline features include:

- **Free-threaded Python is officially supported** (PEP 779).
- **Template string literals, or t-strings** (PEP 750), for custom string processing using the familiar f-string syntax.
- **Deferred evaluation of annotations** (PEP 649).
- **A new `compression.zstd` module** (PEP 784) for Zstandard compression.
- **Multiple interpreters in the standard library** (PEP 734).
- **Syntax highlighting in the REPL**, and colour support in the `unittest`, `argparse`, `json` and `calendar` command-line tools.
- **Official Android binary releases** are now available.
- **UUID versions 6–8** are supported, and generation of versions 3–5 is up to 40% faster.

## A note on signatures and the Windows installer

Two practical changes span both releases. Since Python 3.14, release artifacts no longer carry PGP signatures (PEP 761); **Sigstore is the recommended way to verify downloads**. And on Windows, the traditional installer is being replaced by a **new Python install manager**, available from the Microsoft Store or python.org — the traditional installer will remain available throughout the 3.14 and 3.15 releases.

## Should you upgrade?

- **On 3.15.x:** move to 3.15.3.
- **On 3.14.x:** move to 3.14.11, and plan a move to 3.15 separately.
- **On 3.13 or older:** these releases are a good prompt to plan an upgrade, since the 3.14 and 3.15 lines carry the features above.

Check the full changelog on python.org for the complete list of fixes in each release.

## Sources

- [Python Release Python 3.15.3 — python.org](https://www.python.org/downloads/release/python-3153/)
- [Python Release Python 3.14.11 — python.org](https://www.python.org/downloads/release/python-31411/)
- [What's new in Python 3.15 — docs.python.org](https://docs.python.org/3.15/whatsnew/3.15.html)
- [What's new in Python 3.14 — docs.python.org](https://docs.python.org/3.14/whatsnew/3.14.html)
