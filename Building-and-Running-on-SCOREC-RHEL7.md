## Kokkos

Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

setup the environment

```
module load gcc mpich cmake
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
```

Clone the repo, run cmake, then build and install.

```
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir build-kokkos-cuda-debug-profile-rhel7
cd !$
cmake 
```