# Installing PyTorch3D and SMPLX

### Environment Requirements:

You need to install both PyTorch3D and SMPLX libraries.

### Issue Summary:

While setting up the environment, various numpy-related errors were encountered, with the most frequent being `No module named 'numpy._core'`. Below is a record of how this issue was eventually resolved.

### 1. PyTorch3D Installation Issues:

When using `pip` + `git` to install PyTorch3D, you might encounter errors related to missing `<CPython.h>` header files. If you do not have `sudo` permissions, this issue cannot be resolved easily. It is recommended to use `conda` for installation instead.

### 2. Installation Steps:

Refer to the official [PyTorch3D Installation Guide](https://github.com/facebookresearch/pytorch3d/blob/main/INSTALL.md) and a blog post by another user [here](https://blog.csdn.net/minwtoi/article/details/136444741).

#### 2.1 Create a `conda` environment and install Python:

```bash
conda create -n pytorch3d python=3.9
conda activate pytorch3d
```

#### 2.2 Install the appropriate versions of PyTorch and CUDA:

```bash
conda install pytorch=1.13.0 torchvision pytorch-cuda=11.6 -c pytorch -c nvidia
```

#### 2.3 Install `iopath`:

```bash
conda install -c iopath iopath
```

#### 2.4 Install PyTorch3D:

You can install it via `conda`:

```bash
conda install pytorch3d -c pytorch3d
```

Alternatively, download the specific version directly from the official website:

```bash
conda install https://api.anaconda.org/download/pytorch3d/pytorch3d/0.7.5/linux-64/pytorch3d-0.7.5-py39_cu116_pyt1130.tar.bz2
```

### 3. Solving the numpy Bug:

After installation, try importing numpy. You may encounter various errors, such as the `numpy._core` issue. To check, run the following script:

```bash
python - <<'PY'
import sys, importlib
print("python:", sys.executable, sys.version)
import numpy
print("numpy:", numpy.__version__, numpy.__file__)
try:
    importlib.import_module("numpy._core")
    print("✅ numpy._core import OK")
except Exception as e:
    print("❌ numpy._core import FAILED:", type(e).__name__, e)

try:
    import torch
    print("torch:", torch.__version__, "torch.cuda:", getattr(torch, 'version', None) and torch.version.cuda, "cuda_available:", torch.cuda.is_available())
except Exception as e:
    print("❌ torch import FAILED:", type(e).__name__, e)

try:
    import pytorch3d
    from pytorch3d.transforms import RotateAxisAngle
    print("✅ pytorch3d import OK, version:", pytorch3d.__version__)
except Exception as e:
    print("❌ pytorch3d import FAILED:", type(e).__name__, e)
PY
```

If you encounter the error `ImportError: /path/to/torch/lib/libtorch_cpu.so: undefined symbol: iJIT_NotifyEvent`, you need to downgrade `mkl`. For more information, refer to the [issue on the official PyTorch GitHub](https://github.com/pytorch/pytorch/issues/123097?utm_source=chatgpt.com). Here's how to do it:

#### Downgrade `mkl`:

```bash
conda install mkl=2024.0
```

> Note: Since `mkl` is a rather low-level library, I did not use `--no-deps` at this stage.

#### Downgrade numpy:

If after downgrading `mkl`, Python was upgraded to 2.0+, and SMPLX is no longer compatible, you can downgrade `numpy` again:

```bash
conda install numpy=1.26.4 --no-deps
```

### 4. Install SMPLX:

Finally, install the SMPLX library:

```bash
pip install smplx --no-deps
```
