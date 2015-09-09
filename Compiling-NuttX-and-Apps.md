# Compiling Nutx Applications

## Getting the code

### Prepare dir
Create one dir to hold NuttX RTOS kernel and apps:

```
mkdir nuttx
cd nuttx
```

In the end you will have a structure like this:
```
      |
 +----+----+
 |         |
nuttx/     apps/
```
### NuttX RTOS
```
git clone https://bitbucket.org/patacongo/nuttx.git nuttx
cd nuttx
git submodule init
git submodule update
cd ..
```

### Apps
```
git clone https://bitbucket.org/nuttx/apps.git
```

## Configuring the build
### Install `kconfig-frontends`
Get them here: http://ymorin.is-a-geek.org/projects/kconfig-frontends

Should be straightforvard `./configure, make, make install` procedure, in case of problems consult documentation here: https://bitbucket.org/patacongo/nuttx

### `configure.sh` script
```
cd tools
./configure.sh stm32f3discovery/nsh
```

### Edit configuration
```
make menuconfig
```

- Under `Build Setup`, select `Linux` as a `Build Host Platform`

## Build
```
make -j 16
```

## Build products
```
drasko@Lenin:~/nuttx/nuttx$ ls | grep nuttx
nuttx
nuttx.bin
nuttx.hex
drasko@Lenin:~/nuttx/nuttx$ file nuttx
nuttx: ELF 32-bit LSB executable, ARM, EABI5 version 1 (SYSV), statically linked, not stripped
drasko@Lenin:~/nuttx/nuttx$ 
```


