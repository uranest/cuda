# cuda

CUDA for Ura.

Open the first CUDA device and read its name.

## Use

```
use "@/core"
use "@/cuda"

fn main() i32:
    match Cuda::open():
        case ok(gpu):
            io::out($"{gpu.name()}\n")
        case fail(why):
            io::err($"{why}\n")
            return 1
    return 0
```

The machine needs the CUDA driver library.

## Files

```
cuda.ura
cuda/bindings.ura
cuda/device.ura
```

If the library is missing, `Cuda::open` fails with a clear reason.
