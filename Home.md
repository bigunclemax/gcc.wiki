# Sync3 QNX GCC 11.2 toolchain for Linux  
This toolchain consists of two parts:
- GNU GCC 11.2 and Binutils 2.38
- Sysroot from QNX SPD 6.5

## Installation from pre-build package
1. [Download GCC](https://disk.yandex.ru/d/YO74T3qg2SkF5w) and extract it to any folder
2. [Download Sysroot](https://disk.yandex.ru/d/lBG0SUsqjkMjKw) and extract it to a following folder:
    `/path_to_unpacked_gcc/arm-fmods-nto-qnx6.5.0eabi/sys-root/`
3. ????
4. PROFIT!!!

## Compile simple C program
```shell
echo $'#include<stdio.h>\nvoid main(){printf("Hello!");}' | /path_to_unpacked_gcc/bin/arm-fmods-nto-qnx6.5.0eabi-gcc  -o out.exe -xc -
```

## Compile simple C++ program
```shell
echo $'#include<iostream>\nint main(){std::cout<<"Hello!"<<std::endl;return 0;}' | /path_to_unpacked_gcc/bin/arm-fmods-nto-qnx6.5.0eabi-g++  -o out.exe -xc++ -
```

## Build from source
If you want to build your own toolchain feel free to use this [instruction](https://github.com/bigunclemax/gcc/wiki/Build-from-sources)


## Known problems

### 1. Missing c++ libs on target
`ldd:FATAL: Could not load library libgcc_s.so.1`

When you compile your c++ program with bundled c++ libs then a binary will be require several c++ from toolchain (such as `libstdc++.so.6` and `libgcc_s.so.1`)  
There are 2 ways(at least) to solve this:
 - put this libs on target at one of the folder which present in lld search path (execute `echo $LD_LIBRARY_PATH` for listing this folders)  
 - put this libs at any folder what you wish and execute your program with preloaded libs by command: `LD_PRELOAD=/tmp/libgcc_s.so.1:/tmp/libstdc++.so.6 /tmp/my.exe`