# THIS IS DEPRECATED: Docker NVCC expose should be fixed

## BUT, i'm going to leave it here if anyone else runs into build issues

# Intro
 
Let me preface this by saying this has been a nightmare in every aspect. I have experimented with multiple build systems, combinations thereof, and manual installations, and have found pitfalls every step of the way

# The big issue
The gaussian splatting research code includes two submodules `simple-knn` and `diff-gaussian-rasterize`, both of which are `pytorch CUDAExtension/CPPExtension's`, which allow for extensions to pytorch's codebase without a ton of boilerplate and maintaining the speed of C++ and CUDA code. The traditional way to install these, and that which is done by the original build system `conda` is through `pip` and `nvcc`, the cuda compiler.  `pip` uses `setuptools` to do this.

This should be easy, right? Well, during build stage, there is no (at least from my numerous tries) way to expose `nvcc` from host to docker. Its only available once the container runs. Basically, when setting up `CUDAExtension`'s, the pytorch source code can't find the `nvcc` path, even though its clearly on the host, and even if you use a `cuDNN/nvcc` specific nvidia image it wont be found.

The relevant except is from `pytorch/cpp_extension.py`
```python
def _find_cuda_home() -> Optional[str]:
    """Find the CUDA install path."""
    # Guess #1
    cuda_home = os.environ.get('CUDA_HOME') or os.environ.get('CUDA_PATH')
    if cuda_home is None:
        # Guess #2
        nvcc_path = shutil.which("nvcc")
        if nvcc_path is not None:
            cuda_home = os.path.dirname(os.path.dirname(nvcc_path))
        else:
            # Guess #3
            if IS_WINDOWS:
                cuda_homes = glob.glob(
                    'C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v*.*')
                if len(cuda_homes) == 0:
                    cuda_home = ''
                else:
                    cuda_home = cuda_homes[0]
            else:
                cuda_home = '/usr/local/cuda'
            if not os.path.exists(cuda_home):
                cuda_home = None
    if cuda_home and not torch.cuda.is_available():
        print(f"No CUDA runtime is found, using CUDA_HOME='{cuda_home}'",
              file=sys.stderr)
    return cuda_home
```
Which will set `CUDA_HOME = none` globally.  Thus, when you, or the build system inevitably does `python submodules/*/setup.py bdist_wheel`, which requires nvcc, pytorch then goes to 
```python
def _join_cuda_home(*paths) -> str:
    """
    Join paths with CUDA_HOME, or raises an error if it CUDA_HOME is not set.

    This is basically a lazy way of raising an error for missing $CUDA_HOME
    only once we need to get any CUDA-specific path.
    """
    if CUDA_HOME is None:
        raise OSError('CUDA_HOME environment variable is not set. '
                      'Please set it to your CUDA install root.')
    return os.path.join(CUDA_HOME, *paths)
```
And we get the familiar `CUDA_HOME` is not set error. As an aside, this happens if you have the gaussian splatting source code on windows and try building with `conda` on wsl. Basically, `nvcc` and source code **MUST*** be on the same OS.

So, this leaves a couple routes we can take:
1. Manually build the wheels on host machine with `nvcc` and `pip` in python wheels, copy them to image and install during build stage. This requires a lot of needless compatibility work to make sure everything lines up for each unique device you would want to deploy this container to. (You could try using the `manylinux` docker container to boost compatibility across devices, this seems like more work than its worth)
2. Build the rest of the container first, use another build system or shell script to build the wheels and install them. Basically delay some build as well as delay the entry point for the service. *This is what I have opted for*.
4. Figure out a way to expose `nvcc` to docker build stage. *This would be ideal*.

## Building Wheels on host 
When installing via `pip` there are three things you must watch out for
1. The architectures (and OS major version for image) of the host and image must be identical. You cannot build these extensions on a Ubuntu 22.04 machine, and use a 20.04 image and expect these to work. (In this case `glibc` can't go past 2.31 for Ubuntu 20.04 but current version for 22.04 is 2.35). This seems like a non issue, but comes into play with the next thing to look out for.
2. Pytorch must be compiled with the same version of CUDA as what is installed on the host, and what is the base image for our container. For instance, the authors use predominately `CUDA 11.7`, which requires `pytorch 2.0.1, torchvision 0.15.2, torchaudio 2.0.2`. So, lets just use `CUDA 11.7` on the host, but wait, there is no `nvidia-cuda11.7-devel-ubuntu-xx` image for `Ubuntu 22.04`, only `Ubuntu 20.04`. You will run into issues with library versioning's, so you could probably statically link all those libraries, but nvidia cuda images are already incredibly large (upwards of 15 GB).
3. Your python and pip versions must match with that required by pytorch, and in turn the python version to compile the wheels must be the same across host and container

## Delayed wheel building
This is the most pain-free approach I have found so far. Since docker is in itself a build system, it really makes no sense to combine it with `conda` like the gaussian splatting original implementation uses. As such, I have moved all the relevant `conda` packages to their `PyPI` counterparts for use with `pip`. A thing to note is that we need specific older versions of python, which aren't in the apt default repository, so we add `deadsnakes-ppa`. Long story short, we install every thing we can that doesn't require `nvcc` from the docker build stage, and run a shell script to build the submodules and install them, and then redirect to the relevant `main.py` for the nerf-worker service.