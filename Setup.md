# RISC-V LLVM Setup

You will need the RISC-V gcc toolchain to make the LLVM compiler generate RISC-V executables. You can run the RISC-V executables with QEMU or other RISC-V simulator. The following steps are verified on Ubuntu 20.04.5.

## Setup Steps

1. Update your Linux system. 

```
sudo apt-get -y install \
  binutils build-essential libtool texinfo \
  gzip zip unzip patchutils curl git \
  make cmake ninja-build automake bison flex gperf \
  grep sed gawk python bc \
  zlib1g-dev libexpat1-dev libmpc-dev \
  libglib2.0-dev libfdt-dev libpixman-1-dev 

``` 

2. Get the RISCV GNU Toolchain:

```
mkdir riscv
cd riscv
mkdir _install

git clone --recursive https://github.com/riscv/riscv-gnu-toolchain
pushd riscv-gnu-toolchain

#build gcc, binutils, newlib 
./configure --prefix=`pwd`/../_install --enable-multilib
make -j2

#build qemu
make -j2 build-qemu
popd
```

3. Get and build LLVM from this repository. 

```
git clone https://github.com/lhuang-pvamu/llvm-project.git riscv-llvm
pushd riscv-llvm
mkdir _build
cd _build

cmake -S ../llvm -G Ninja -DCMAKE_INSTALL_PREFIX="../../_install" \ 
-DCMAKE_BUILD_TYPE=Debug  -DLLVM_ENABLE_PROJECTS=clang \
-DBUILD_SHARED_LIBS=True -DLLVM_OPTIMIZED_TABLEGEN=ON \
-DLLVM_BUILD_TESTS=False \ 
-DDEFAULT_SYSROOT="../../_install/riscv64-unknown-elf" \ 
-DGCC_INSTALL_PREFIX="../../_install \
-DLLVM_ENABLE_PROJECTS="clang;lld" \ 
-DLLVM_DEFAULT_TARGET_TRIPLE="riscv64-unknown-elf" \
-DLLVM_TARGETS_TO_BUILD="RISCV"

cmake --build . --target install
popd
```

4. Test Hello-world
```
cat >hello.c <<END
#include <stdio.h>

int main(){
  printf("Hello RISCV!\n");
  return 0;
}
END

clang --sysroot={your_riscv_toolchain_dir}/riscv64-unknown-elf --gcc-toolchain={your_riscv_toolchain_dir} --target=riscv64 -march=rv64gcv hello.c -o hello

~/riscv/qemu/linux/RISCV/qemu-riscv64 -cpu rv64 -L ~/riscv/toolchain/clang/linux/RISCV/sysroot/ ./hello

```

If you see "Hello RISCV!", you are done.

You may save the qemu command in a new environment variable to shortcut the command: 
```
export QEMU_BIN="~/riscv/qemu/linux/RISCV/qemu-riscv64 -cpu rv64 -L ~/riscv/toolchain/clang/linux/RISCV/sysroot/"

$QEMU_BIN ./hello
```

