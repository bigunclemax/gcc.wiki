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
