# prebuilts-build-tools-aarch64-termux

AOSP-shaped host build-tools boundary for Android/aarch64 Termux.

This repository follows the official `platform/prebuilts/build-tools` project
boundary. It is not one repository per ELF. The first committed component is the
portable CPython host runtime required by Kleaf's `py_toolchain`.

## Current layout

```text
path/aarch64-termux/python3 -> ../../aarch64-termux/bin/python3
aarch64-termux/
├── bin/
│   ├── python -> python3
│   └── python3
└── python/
    ├── bin/python3.13
    ├── lib/python3.13/
    └── include/
```

The `python3` launcher sets `PYTHONHOME` relative to this tree and does not use
Termux `$PREFIX` to locate Python or its standard library.

## Provenance

- CPython: 3.13.7
- CPython source SHA256:
  `5462f9099dfd30e238def83c71d91897d8caa5ff6ebc7a50f14d4802cdaaa79a`
- Android target: `aarch64-linux-android`, API 28
- NDK: `29.0.14206865`
- Source build repository:
  `https://github.com/Gong-Mi/prebuilts-python-aarch64-termux`
- Input portable bundle SHA256:
  `5570180a4543116772488a1fa8130586f0050265b8d7dfd50188638cf7892743`
- Input CI run: `31798013250`

## Scope boundary

This initial import contains the real Python bundle only. `bash`, coreutils,
`dtc`, `bc`, `pahole`, `stg`, and other host tools are not claimed complete yet.
They will be added under the same AOSP project boundary after each tool has an
Android/Bionic build and runtime audit.

Clang/LLVM is intentionally not part of this repository: the first Kleaf
migration uses the Termux system Clang/LLVM and does not upload a Clang prebuilt.

## Kleaf integration target

The manifest-facing path is intended to be mounted as:

```text
prebuilts/build-tools/path/aarch64-termux/python3
```

The corresponding `kernel/build/kleaf/bazel.sh` and toolchain configuration still
need an explicit aarch64-Termux path adaptation before Kleaf can consume it.
