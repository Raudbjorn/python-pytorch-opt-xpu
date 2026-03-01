# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Maintainer: Torsten Keßler <tpkessler@archlinux.org>
# Maintainer: Jakub Klinkovský <lahwaacz at archlinux dot org>
# Contributor: Stephen Zhang <zsrkmyn at gmail dot com>
# Modified: XPU-only build for Intel Arc GPUs

_pkgname=pytorch
pkgbase="python-${_pkgname}"
pkgname=("${pkgbase}-opt-xpu")
_tag=v2.11.0-rc3
pkgver=2.11.0rc3
pkgrel=1
_pkgdesc='Tensors and Dynamic neural networks in Python with strong GPU acceleration'
pkgdesc="${_pkgdesc} (with Intel XPU support)"
arch=('x86_64')
url="https://pytorch.org"
license=('BSD-3-Clause-Modification')
depends=(
  abseil-cpp
  eigen
  gcc-libs
  gflags
  glibc
  google-glog
  intel-compute-runtime
  intel-oneapi-base-toolkit
  intel-oneapi-mkl
  level-zero-loader
  libuv
  numactl
  onednn
  openmp
  openmpi
  protobuf
  pybind11
  python
  python-filelock
  python-fsspec
  python-jinja
  python-networkx
  python-numpy
  python-sympy
  python-typing_extensions
  python-yaml
  qt6-base
  vulkan-icd-loader
)
makedepends=(
  cmake
  doxygen
  git
  level-zero-headers
  ninja
  onednn
  pkgconfig
  python-build
  python-installer
  python-setuptools
  python-yaml
  shaderc
  vulkan-headers
)
optdepends=(
  'python-onnxscript: for the ONNX exporter'
)
conflicts=(python-pytorch)
provides=(python-pytorch=${pkgver} python-pytorch-xpu=${pkgver})
source=("${_pkgname}::git+https://github.com/pytorch/pytorch.git#tag=${_tag}"
        # generated using parse-submodules
        "${pkgbase}-FP16::git+https://github.com/Maratyszcza/FP16.git"
        "${pkgbase}-FXdiv::git+https://github.com/Maratyszcza/FXdiv.git"
        "${pkgbase}-NNPACK::git+https://github.com/Maratyszcza/NNPACK.git"
        "${pkgbase}-NVTX::git+https://github.com/NVIDIA/NVTX.git"
        "${pkgbase}-PeachPy::git+https://github.com/malfet/PeachPy.git"
        "${pkgbase}-VulkanMemoryAllocator::git+https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git"
        "${pkgbase}-aiter::git+https://github.com/ROCm/aiter.git"
        "${pkgbase}-XNNPACK::git+https://github.com/google/XNNPACK.git"
        "${pkgbase}-benchmark::git+https://github.com/google/benchmark.git"
        "${pkgbase}-composable_kernel::git+https://github.com/ROCm/composable_kernel.git"
        "${pkgbase}-cpp-httplib::git+https://github.com/yhirose/cpp-httplib.git"
        "${pkgbase}-cpuinfo::git+https://github.com/pytorch/cpuinfo.git"
        "${pkgbase}-cudnn-frontend::git+https://github.com/NVIDIA/cudnn-frontend.git"
        "${pkgbase}-cutlass::git+https://github.com/NVIDIA/cutlass.git"
        "${pkgbase}-fbgemm::git+https://github.com/pytorch/fbgemm"
        "${pkgbase}-fbjni::git+https://github.com/facebookincubator/fbjni.git"
        "${pkgbase}-flash-attention::git+https://github.com/Dao-AILab/flash-attention.git"
        "${pkgbase}-flatbuffers::git+https://github.com/google/flatbuffers.git"
        "${pkgbase}-fmt::git+https://github.com/fmtlib/fmt.git"
        "${pkgbase}-gemmlowp::git+https://github.com/google/gemmlowp.git"
        "${pkgbase}-gloo::git+https://github.com/pytorch/gloo"
        "${pkgbase}-googletest::git+https://github.com/google/googletest.git"
        "${pkgbase}-ideep::git+https://github.com/intel/ideep"
        "${pkgbase}-ittapi::git+https://github.com/intel/ittapi.git"
        "${pkgbase}-json::git+https://github.com/nlohmann/json.git"
        "${pkgbase}-kineto::git+https://github.com/pytorch/kineto"
        "${pkgbase}-kleidiai::git+https://github.com/ARM-software/kleidiai.git"
        "${pkgbase}-mimalloc::git+https://github.com/microsoft/mimalloc.git"
        "${pkgbase}-mslk::git+https://github.com/meta-pytorch/MSLK.git"
        "${pkgbase}-onnx::git+https://github.com/onnx/onnx.git"
        "${pkgbase}-pocketfft::git+https://github.com/mreineck/pocketfft"
        "${pkgbase}-protobuf::git+https://github.com/protocolbuffers/protobuf.git"
        "${pkgbase}-psimd::git+https://github.com/Maratyszcza/psimd.git"
        "${pkgbase}-pthreadpool::git+https://github.com/Maratyszcza/pthreadpool.git"
        "${pkgbase}-pybind11::git+https://github.com/pybind/pybind11.git"
        "${pkgbase}-sleef::git+https://github.com/shibatch/sleef"
        "${pkgbase}-tensorpipe::git+https://github.com/pytorch/tensorpipe.git"
        fix_include_system.patch
        use-system-libuv.patch
        87773.patch
        glog-0.7.patch
        fix_cmake_prefix_path.patch
        gcc15-pybind11-tuple-fix.patch
        xpu-disable-kineto.patch
        xpu-ops-glog-export.patch
        xpu-sycltla-format-security.patch
        )
b2sums=('SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        'SKIP')
options=('!lto' '!debug')

get_pyver () {
  python -c 'import sys; print(str(sys.version_info[0]) + "." + str(sys.version_info[1]))'
}

prepare() {
  cd "${srcdir}/${_pkgname}"

  # generated using parse-submodules
  git submodule init

  git config submodule."android/libs/fbjni".url "${srcdir}/${pkgbase}"-fbjni
  git config submodule."third_party/NNPACK".url "${srcdir}/${pkgbase}"-NNPACK
  git config submodule."third_party/NNPACK_deps/FP16".url "${srcdir}/${pkgbase}"-FP16
  git config submodule."third_party/NNPACK_deps/FXdiv".url "${srcdir}/${pkgbase}"-FXdiv
  git config submodule."third_party/NNPACK_deps/psimd".url "${srcdir}/${pkgbase}"-psimd
  git config submodule."third_party/NNPACK_deps/pthreadpool".url "${srcdir}/${pkgbase}"-pthreadpool
  git config submodule."third_party/NVTX".url "${srcdir}/${pkgbase}"-NVTX
  git config submodule."third_party/VulkanMemoryAllocator".url "${srcdir}/${pkgbase}"-VulkanMemoryAllocator
  git config submodule."third_party/XNNPACK".url "${srcdir}/${pkgbase}"-XNNPACK
  git config submodule."third_party/aiter".url "${srcdir}/${pkgbase}"-aiter
  git config submodule."third_party/benchmark".url "${srcdir}/${pkgbase}"-benchmark
  git config submodule."third_party/composable_kernel".url "${srcdir}/${pkgbase}"-composable_kernel
  git config submodule."third_party/cpp-httplib".url "${srcdir}/${pkgbase}"-cpp-httplib
  git config submodule."third_party/cpuinfo".url "${srcdir}/${pkgbase}"-cpuinfo
  git config submodule."third_party/cudnn_frontend".url "${srcdir}/${pkgbase}"-cudnn-frontend
  git config submodule."third_party/cutlass".url "${srcdir}/${pkgbase}"-cutlass
  git config submodule."third_party/fbgemm".url "${srcdir}/${pkgbase}"-fbgemm
  git config submodule."third_party/flash-attention".url "${srcdir}/${pkgbase}"-flash-attention
  git config submodule."third_party/flatbuffers".url "${srcdir}/${pkgbase}"-flatbuffers
  git config submodule."third_party/fmt".url "${srcdir}/${pkgbase}"-fmt
  git config submodule."third_party/gemmlowp/gemmlowp".url "${srcdir}/${pkgbase}"-gemmlowp
  git config submodule."third_party/gloo".url "${srcdir}/${pkgbase}"-gloo
  git config submodule."third_party/googletest".url "${srcdir}/${pkgbase}"-googletest
  git config submodule."third_party/ideep".url "${srcdir}/${pkgbase}"-ideep
  git config submodule."third_party/ittapi".url "${srcdir}/${pkgbase}"-ittapi
  git config submodule."third_party/kineto".url "${srcdir}/${pkgbase}"-kineto
  git config submodule."third_party/kleidiai".url "${srcdir}/${pkgbase}"-kleidiai
  git config submodule."third_party/mimalloc".url "${srcdir}/${pkgbase}"-mimalloc
  git config submodule."third_party/mslk".url "${srcdir}/${pkgbase}"-mslk
  git config submodule."third_party/nlohmann".url "${srcdir}/${pkgbase}"-json
  git config submodule."third_party/onnx".url "${srcdir}/${pkgbase}"-onnx
  git config submodule."third_party/pocketfft".url "${srcdir}/${pkgbase}"-pocketfft
  git config submodule."third_party/protobuf".url "${srcdir}/${pkgbase}"-protobuf
  git config submodule."third_party/pybind11".url "${srcdir}/${pkgbase}"-pybind11
  git config submodule."third_party/python-peachpy".url "${srcdir}/${pkgbase}"-PeachPy
  git config submodule."third_party/sleef".url "${srcdir}/${pkgbase}"-sleef
  git config submodule."third_party/tensorpipe".url "${srcdir}/${pkgbase}"-tensorpipe

  git -c protocol.file.allow=always submodule update --init --recursive

  # Fix cmake prefix path (FS#78665)
  patch -Np1 --forward -i "${srcdir}"/fix_cmake_prefix_path.patch || true

  # Use system libuv
  patch -Np1 --forward -i "${srcdir}"/use-system-libuv.patch || true

  # Fix building against glog 0.6
  patch -Np1 --forward -i "${srcdir}/87773.patch" || true

  # Fix building against glog 0.7
  patch -p1 --forward -i "${srcdir}/glog-0.7.patch" || true

  # https://bugs.archlinux.org/task/64981
  patch -N torch/utils/cpp_extension.py "${srcdir}"/fix_include_system.patch || true

  # Remove cmake/ninja from pyproject.toml build deps (system packages, not pip)
  # and relax setuptools version constraint
  sed -i '/"cmake>=3.27",/d; /"ninja",/d; s/"setuptools>=70.1.0,<82"/"setuptools"/; s/"setuptools>=70.1.0,<80.0"/"setuptools"/' pyproject.toml

  # GCC 15: fix pybind11 lambda return type deduction with heterogeneous py::make_tuple
  patch -Np1 --forward -i "${srcdir}"/gcc15-pybind11-tuple-fix.patch || true

  # Disable XPUPTI Kineto profiling (Intel PTI not packaged for Arch)
  patch -Np1 --forward -i "${srcdir}"/xpu-disable-kineto.patch || true

  # Fix glog 0.7+ GLOG_USE_GLOG_EXPORT for all XPU SYCL targets (icpx)
  patch -Np1 --forward -i "${srcdir}"/xpu-ops-glog-export.patch || true

  # Fix SYCLTLA cmake stripping "-Werror=format" from "-Werror=format-security"
  patch -Np1 --forward -i "${srcdir}"/xpu-sycltla-format-security.patch || true
}

build() {
  cd "${srcdir}/${_pkgname}"
  echo "Building with XPU (Intel GPU) support"

  export VERBOSE=1
  export PYTORCH_BUILD_VERSION="${pkgver}"
  export PYTORCH_BUILD_NUMBER=1

  # Check tools/setup_helpers/cmake.py, setup.py and CMakeLists.txt for a list of flags that can be set via env vars.
  export BUILD_TEST=OFF
  export ATEN_NO_TEST=ON
  export USE_MKLDNN=ON
  export BUILD_CUSTOM_PROTOBUF=OFF
  export USE_GFLAGS=ON
  export USE_GLOG=ON
  export USE_VULKAN=ON
  export USE_OBSERVERS=ON
  export USE_SYSTEM_PYBIND11=ON
  export USE_SYSTEM_EIGEN_INSTALL=ON
  export USE_GOLD_LINKER=ON

  # Disable CUDA/ROCm/NCCL/MAGMA — XPU only
  export USE_CUDA=0
  export USE_CUDNN=0
  export USE_ROCM=0
  export USE_NCCL=OFF
  export USE_MAGMA=OFF

  # Intel XPU via SYCL — icx/icpx needed by xpu_mkldnn_proj
  export USE_XPU=1
  export SYCL_INCLUDE_DIR=/opt/intel/oneapi/compiler/latest/include/sycl
  export SYCL_LIBRARY_DIR=/opt/intel/oneapi/compiler/latest/lib
  export CMAKE_PREFIX_PATH="/opt/intel/oneapi/compiler/latest;/opt/intel/oneapi/mkl/latest${CMAKE_PREFIX_PATH:+;${CMAKE_PREFIX_PATH}}"
  export PATH="/opt/intel/oneapi/compiler/latest/bin${PATH:+:${PATH}}"
  export LD_LIBRARY_PATH="/opt/intel/oneapi/compiler/latest/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
  # Only AOT compile for Arc A770 (DG2) — compiling for all 8 targets crashes IGC
  export TORCH_XPU_ARCH_LIST=dg2

  # Host compiler
  export CC=gcc
  export CXX=g++
  export CXXFLAGS+=" -Wno-error=maybe-uninitialized"

  # Fix build issues for onnx with cmake 4.0
  export CMAKE_POLICY_VERSION_MINIMUM=3.5

  python -m build --wheel --no-isolation
}

package_python-pytorch-opt-xpu() {
  cd "${srcdir}/${_pkgname}"

  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  pytorchpath="usr/lib/python$(get_pyver)/site-packages/torch"
  install -d "${pkgdir}/usr/lib"

  # put CMake files in correct place
  mv "${pkgdir}/${pytorchpath}/share/cmake" "${pkgdir}/usr/lib/cmake"

  # put C++ API in correct place
  mv "${pkgdir}/${pytorchpath}/include" "${pkgdir}/usr/include"
  find "${pkgdir}/${pytorchpath}"/lib/ -type f,l \( -iname '*.so' -or -iname '*.so*' \) -print0 | while read -rd $'\0' _lib; do
    mv "${_lib}" "${pkgdir}"/usr/lib/
  done

  # Clean up duplicates with Arch packages
  rm -vrf $(ls -d "${pkgdir}"/usr/include/* | grep -v "/ATen$\|/caffe2$\|/c10$\|/torch$\|/tensorpipe$")

  # Python module is hardcoded so look there at runtime
  ln -s /usr/include "${pkgdir}/${pytorchpath}/include"
  find "${pkgdir}"/usr/lib -maxdepth 1 -type f,l \( -iname '*.so' -or -iname '*.so*' \) -print0 | while read -rd $'\0' _lib; do
    ln -s ${_lib#"$pkgdir"} "${pkgdir}/${pytorchpath}/lib/"
  done
}

# vim:set ts=2 sw=2 et:
