# Sync3 toolchain

## Build Binary utilities (binutils-2.37)
### Sources
Download and unpack  
`wget https://ftp.gnu.org/gnu/binutils/binutils-2.38.tar.gz`

### Build and install
`PREFIX=/home/user/bak/Documents/Focus/apim/toolchain_gcc_11/install`
```shell
mkdir objdir
cd objdir
../configure --target=arm-fmods-nto-qnx6.5.0eabi LDFLAGS="--static" --disable-nls --enable-lto --prefix=$PREFIX
make
make install
```

## Build GCC 11.2.0

Based on work https://community.qnx.com/sf/scm/do/listRepositories/projects.toolchain/scm

http://community.qnx.com/viewvc/?root=core-dev-tools&root=core-dev-tools&system=exsy1011

### Sources
https://github.com/bigunclemax/gcc

### Configure
`SYSROOT_PATH=/home/user/qnx_sysroot`  
`BINUTILS_PREFIX=/home/user/qnx_binutils/bin/`  
`PREFIX=/home/user/install`  

```shell
../configure --srcdir=.. --with-default-libstdcxx-abi=gcc4-compatible --enable-libmudflap --enable-gnu-indirect-function=no --with-as=$BINUTILS_PREFIX/arm-fmods-nto-qnx6.5.0eabi-as --with-ld=$BINUTILS_PREFIX/arm-fmods-nto-qnx6.5.0eabi-ld --with-system-zlib --with-float=softfp --with-arch=armv7-a --with-fpu=vfpv3 --prefix=$PREFIX --enable-threads=posix --enable-__cxa_atexit --enable-languages=c++ --disable-werror --with-sysroot=$SYSROOT_PATH --target=arm-fmods-nto-qnx6.5.0eabi --disable-nls --disable-tls --disable-libssp --disable-libstdcxx-pch --enable-libgomp --enable-shared --enable-static --enable-multilib --disable-libsanitizer
```

```
make
make install
```

# Known problems
