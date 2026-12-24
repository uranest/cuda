<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">cuda</h1>

<p align="center">
  CUDA for <a href="https://github.com/uranest/ura">ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
</p>

---

CUDA for Ura.

Open the first CUDA device and read its name.

## Use

```
use "@/core"
use "@/cuda"

fn main() i32:
    gpu Cuda = match Cuda::open():
               case fail(why):
                   io::fatal(why)
                   return 1
               case ok(got): got
    io::out($"{gpu.name()}\n")
    return 0
```

The machine needs the CUDA driver library.

## Files

```
_.ura
bindings/_.ura
device/_.ura
```

If the library is missing, `Cuda::open` fails with a clear reason.

## Native library

```
make          # copy libcuda if it is present, any OS and arch
make check
```

`ura install` installs the Ura package. The C library is installed by `make` in that package folder. If the C library is missing, the package prints the full folder path and the command to copy: `make -C` followed by that path.

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

No demo app in this tree uses it yet.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
