# How to build and test in Nuclei QEMU

1. Clone or download opencv source code from nuclei/4.x branch

~~~shell
git clone -b nuclei/4.x https://github.com/Nuclei-Software/opencv.git
cd opencv
export OPENCV_ROOT=$(pwd)
~~~

2. Install required tools

~~~shell
# install required tools for build opencv, detailed see https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html
sudo apt install -y cmake g++ wget unzip
# download nuclei riscv gnu linux toolchain
wget https://www.nucleisys.com/upload/files/nuclei_riscv_glibc_prebuilt_linux64_2022.04.tar.bz2
tar -xjf nuclei_riscv_glibc_prebuilt_linux64_2022.04.tar.bz2
# set extracted toolchain path
export RISCV_GCCROOT=$(readlink -f gcc)
echo $RISCV_GCCROOT
~~~

3. Create build directory for opencv with rvv

~~~shell
mkdir build && cd build
# build using nuclei gcc
cmake -DCMAKE_TOOLCHAIN_FILE=../platforms/linux/nuclei-gcc.toolchain.cmake -D BUILD_SHARED_LIBS=OFF -DRISCV_GCC_INSTALL_ROOT=${RISCV_GCCROOT} ..
make -j8
// the binaries are generated in bin/ folder
~~~

4. Build Nuclei Linux SDK

~~~shell
# make sure nuclei linux sdk is cloned and clean
cd /path/to/nuclei_linux_sdk
git fetch
git switch dev_nuclei_5.18 # make sure the workspace is clean before switch branch
# make sure submodule is update
git submodule update
/// before run in qemu. please change TIMERCLK_FREQ from 32768 to 1000000 in conf/demosoc/nuclei_rv64imafdc.dts
make CORE=ux900fd SOC=demosoc ARCH_EXT=v freeloader bootimages
// do copy the opencv binaries from opencv build folder
cp -r ${OPENCV_ROOT}/build/bin/opencv_test_core work/demosoc/buildroot_initramfs_sysroot/root/
// run in qemu, make sure the binaries are copied to sysroot before run_qemu
make CORE=ux900fd SOC=demosoc ARCH_EXT=v run_qemu
~~~

**now in qemu riscv linux, login using user/pwd: root/nuclei**

~~~shell
// execute command in qemu
cat /proc/cpuinfo
chmod +x opencv_test_core
./opencv_test_core --gtest_filter="hal*"
~~~

**Here is the sample output**

~~~shell
# ./opencv_test_core --gtest_filter="hal*"
CTEST_FULL_OUTPUT
OpenCV version: 4.6.0-dev
OpenCV VCS version: 4.6.0-50-ge6df30a90c
Build type: Release
Compiler: /home/share/devtools/toolchain/nuclei_gnu/linux64/glibc/2022.04/gcc/bin/riscv-nuclei-linux-gnu-g++  (ver 10.2.0)
Parallel framework: pthreads (nthreads=8)
CPU features: RVV
OpenCL is disabled
TEST: Skip tests with tags: 'mem_6gb', 'verylong'
Note: Google Test filter = hal*
[==========] Running 23 tests from 3 test cases.
[----------] Global test environment set-up.
[----------] 21 tests from hal_intrin128
[ RUN      ] hal_intrin128.uint8x16_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_uint8()
[       OK ] hal_intrin128.uint8x16_CPP_EMULATOR (680 ms)
[ RUN      ] hal_intrin128.int8x16_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_int8()
[       OK ] hal_intrin128.int8x16_CPP_EMULATOR (386 ms)
[ RUN      ] hal_intrin128.uint16x8_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_uint16()
[       OK ] hal_intrin128.uint16x8_CPP_EMULATOR (321 ms)
[ RUN      ] hal_intrin128.int16x8_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_int16()
[       OK ] hal_intrin128.int16x8_CPP_EMULATOR (357 ms)
[ RUN      ] hal_intrin128.int32x4_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_int32()
[       OK ] hal_intrin128.int32x4_CPP_EMULATOR (257 ms)
[ RUN      ] hal_intrin128.uint32x4_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_uint32()
[       OK ] hal_intrin128.uint32x4_CPP_EMULATOR (288 ms)
[ RUN      ] hal_intrin128.uint64x2_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_uint64()
[       OK ] hal_intrin128.uint64x2_CPP_EMULATOR (150 ms)
[ RUN      ] hal_intrin128.int64x2_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_int64()
[       OK ] hal_intrin128.int64x2_CPP_EMULATOR (92 ms)
[ RUN      ] hal_intrin128.float32x4_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_float32()
[       OK ] hal_intrin128.float32x4_CPP_EMULATOR (242 ms)
[ RUN      ] hal_intrin128.float64x2_CPP_EMULATOR
SIMD128: void opencv_test::hal::intrin128::opt_EMULATOR_CPP::test_hal_intrin_float64()
[       OK ] hal_intrin128.float64x2_CPP_EMULATOR (159 ms)
[ RUN      ] hal_intrin128.uint8x16_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_uint8()
[       OK ] hal_intrin128.uint8x16_BASELINE (1560 ms)
[ RUN      ] hal_intrin128.int8x16_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_int8()
[       OK ] hal_intrin128.int8x16_BASELINE (873 ms)
[ RUN      ] hal_intrin128.uint16x8_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_uint16()
[       OK ] hal_intrin128.uint16x8_BASELINE (808 ms)
[ RUN      ] hal_intrin128.int16x8_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_int16()
[       OK ] hal_intrin128.int16x8_BASELINE (739 ms)
[ RUN      ] hal_intrin128.int32x4_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_int32()
[       OK ] hal_intrin128.int32x4_BASELINE (640 ms)
[ RUN      ] hal_intrin128.uint32x4_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_uint32()
[       OK ] hal_intrin128.uint32x4_BASELINE (348 ms)
[ RUN      ] hal_intrin128.uint64x2_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_uint64()
[       OK ] hal_intrin128.uint64x2_BASELINE (205 ms)
[ RUN      ] hal_intrin128.int64x2_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_int64()
[       OK ] hal_intrin128.int64x2_BASELINE (147 ms)
[ RUN      ] hal_intrin128.float32x4_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_float32()
[       OK ] hal_intrin128.float32x4_BASELINE (361 ms)
[ RUN      ] hal_intrin128.float64x2_BASELINE
SIMD128: void opencv_test::hal::intrin128::cpu_baseline::test_hal_intrin_float64()
[       OK ] hal_intrin128.float64x2_BASELINE (567 ms)
[ RUN      ] hal_intrin128.float16x8_FP16
[     SKIP ] Unsupported hardware: FP16 is not available
[       OK ] hal_intrin128.float16x8_FP16 (151 ms)
[----------] 21 tests from hal_intrin128 (9910 ms total)

[----------] 1 test from hal_intrin256
[ RUN      ] hal_intrin256.float16x16_FP16
[     SKIP ] Unsupported: FP16 is not available
[       OK ] hal_intrin256.float16x16_FP16 (17 ms)
[----------] 1 test from hal_intrin256 (22 ms total)

[----------] 1 test from hal_intrin512
[ RUN      ] hal_intrin512.float16x32_FP16
[     SKIP ] Unsupported: FP16 is not available
[       OK ] hal_intrin512.float16x32_FP16 (18 ms)
[----------] 1 test from hal_intrin512 (29 ms total)

[----------] Global test environment tear-down
[ SKIPSTAT ] 3 tests skipped
[ SKIPSTAT ] TAG='skip_other' skip 3 tests
[==========] 23 tests from 3 test cases ran. (10102 ms total)
[  PASSED  ] 23 tests.
~~~