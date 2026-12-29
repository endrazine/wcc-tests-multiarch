# wcc-tests-multiarch

Cross-architecture build and validation harness for the
[Witchcraft Compiler Collection (WCC)](https://github.com/endrazine/wcc).
Each target architecture is built in its own Docker image (via QEMU
`binfmt_misc` emulation), WCC is compiled and installed with the
[`wcc-installer`](https://github.com/endrazine/wcc-installer), and a set of
`make` targets exercises libification (`wld`), procedural debugging (`wsh`),
application relinking, and lightweight standalone operation on every arch.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25768892.svg)](https://doi.org/10.5281/zenodo.25768892)

## Supported architectures (16)

`amd64`, `i386`, `aarch64`, `arm` (armv7), `s390x`, `ppc64le`, `ppc`,
`ppc64`, `riscv64`, `mips64le`, `sh4`, `m68k`, `sparc64`, `alpha`, `hppa`,
`loong64`.

| Dockerfile | Base image | Architectures |
|---|---|---|
| `Dockerfile` | `debian:trixie` | amd64, aarch64, arm, s390x, ppc64le |
| `Dockerfile-i386` | `debian:trixie` | i386 (built under `linux32`, see below) |
| `unofficial/Dockerfile` | `polyarch/debian-ports` | ppc, ppc64, riscv64, mips64le, sh4, m68k, sparc64, alpha, hppa, loong64 |

WCC is pinned to a single commit for reproducibility — `WCC_REF` in each
Dockerfile (currently `38a57ea8b1d87c03de2faa0587d26d026ffb0bb7`). `WCC_NO_RUST=1` is set: the Rust
demangler is cosmetic and not required by the SAL benchmark, and skipping it
avoids a crates.io/rustup bootstrap that is unreliable under emulation. The
`i386` image builds under `linux32` so that `uname -m` reports `i686` inside
the 32-bit-userspace/64-bit-kernel container, which keeps WCC's amd64-only
linker script and `-masm=intel` correctly disabled for a 32-bit target.

## Prerequisites

- Docker with `buildx` and QEMU `binfmt_misc` handlers registered:
  ```sh
  docker run --privileged --rm tonistiigi/binfmt --install all
  ```

## Build from source

```sh
make all                              # amd64, aarch64, arm, s390x, ppc64le
docker build --platform=linux/386 . -f Dockerfile-i386 -t wcc-386:latest
cd unofficial && make all && cd ..    # the 10 debian-ports architectures
```

## Pull prebuilt images

All architectures are published as per-arch tags of a single repository,
[`endrazine/wcc-multiarch`](https://hub.docker.com/r/endrazine/wcc-multiarch/tags):

```sh
for a in amd64 i386 aarch64 arm s390x ppc64le ppc ppc64 riscv64 \
         mips64le sh4 m68k sparc64 alpha hppa loong64; do
  docker pull endrazine/wcc-multiarch:$a
done
```

## Validation targets

```sh
make testwld           # wld (libification tool) available on each arch
make testwsh           # wsh present and reporting its version
make testrelinking     # relink apache2 -> ap2loglevel prints "log level: 6"
make testcomplex       # full-application libification (Apache): "Loading of Library successful"
make export-lightweight  # export standalone wsh-<arch> + runtime deps into /tmp/wsh
make testlightweight   # run the exported standalone wsh under an explicit ld.so
```

Each built image also writes `/root/wcc-env/manifest.txt` (arch, endianness,
kernel, page size, gcc, libc, and the exact WCC commit) as the per-arch
provenance record.

## Results summary

| Capability | Coverage |
|---|---|
| `wsh` available (procedural debugging / fault oracle) | 16 / 16 |
| `wld` available (libification) | 16 / 16 |
| Application relinking (`ap2loglevel`) | 15 / 16 |
| Complex-application libification (Apache) | 14 / 16 |
| Lightweight standalone `wsh` | validated on the exported subset |

### Known limitations

- **sh4 relinking**: `ap2loglevel` crashes with `qemu: uncaught target signal
  11` under `qemu-sh4` user-mode emulation. This is a QEMU emulation artifact,
  not a `wld` defect — `sh4` complex-application libification succeeds.
- **riscv64 / loong64 complex applications**: not all relocation types are
  handled yet, so full-application libification is not complete on these two;
  `wld`/`wsh` availability and relinking are unaffected.
- **hppa**: WCC is built `-no-pie` here, because PA-RISC's non-PIC static
  `libsframe.a` cannot be linked into a PIE (binutils raises an internal error
  on `R_PARISC_DPREL21L`). `wcc` does not need to be position-independent.

## License

MIT (see `LICENSE`).
