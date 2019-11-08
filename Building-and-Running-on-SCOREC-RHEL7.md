The following instructions apply to the SCOREC RedHat 7 systems with NVIDIA Pascal GPUs (`blockade` and `pachisi`).

## Kokkos

Build Kokkos with the serial and CUDA backends with debugging (bounds checking) and profiling (integration with kokkos-tools) enabled.

Setup the environment

```
module load gcc mpich cmake
cuda=/usr/local/cuda-10.1
export PATH=$cuda/bin:$PATH
export LD_LIBRARY_PATH=$cuda/lib64:$LD_LIBRARY_PATH
export root=$PWD
export kk=$root/build-kokkos-cuda-debug-profile-rhel7/install/ # this is where kokkos will be installed
export kksrc=$root/kokkos
```

Clone the repo, run cmake, then build and install.

```
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 2.9.00
cd -
mkdir build-kokkos-cuda-debug-profile-rhel7
cd !$
cmake ../kokkos -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper -DCMAKE_CXX_FLAGS= -DKOKKOS_ARCH=Pascal61 -DKOKKOS_ENABLE_SERIAL=ON -DKOKKOS_ENABLE_OPENMP=off -DKOKKOS_ENABLE_CUDA=on -DKOKKOS_ENABLE_CUDA_LAMBDA=on -DKOKKOS_ENABLE_DEBUG=on -DKOKKOS_ENABLE_PROFILING=on -DCMAKE_INSTALL_PREFIX=$kk
make install -j8
```

## Omega_h

Setup the environment - the following assumes that the kokkos build environment was setup

```
export MPICH_CXX=$kksrc/bin/nvcc_wrapper
export oh=$root/build-omegah-cuda-rhel7/install # this is where omega_h will be installed
```

Clone the repo, run cmake, then build and install.

```
git clone git@github.com:SNLComputation/omega_h.git
cd omega_h
git checkout v9.29.2
cd -
mkdir build-omegah-cuda-rhel7
cd !$
cmake ../omega_h/ -DCMAKE_INSTALL_PREFIX=$oh -DBUILD_SHARED_LIBS=OFF -DOmega_h_USE_CUDA=on -DOmega_h_CUDA_ARCH=sm_61 -DOmega_h_USE_MPI=on -DCMAKE_CXX_COMPILER=`which mpicxx` -DOmega_h_USE_Kokkos=ON -DKokkos_PREFIX=$kk/lib/CMake/
make install -j8 # this takes a few minutes
```

## particle_structures


Setup the environment - the following assumes that the kokkos and omega_h build environments were setup

```
export CMAKE_PREFIX_PATH=$kk:$CMAKE_PREFIX_PATH
export ps=$root/build-ps-cuda-rhel7/install
```

Clone the repo, run cmake, then build and install.

```
git clone git@github.com:SCOREC/particle_structures.git
mkdir build-ps-cuda-rhel7
cd !$
cmake ../particle_structures -DCMAKE_CXX_COMPILER=mpicxx -DENABLE_KOKKOS=ON -DCMAKE_BUILD_TYPE=DEBUG -DCMAKE_INSTALL_PREFIX=$ps
make install -j8
ctest # all tests should pass
```