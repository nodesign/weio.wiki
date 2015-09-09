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

## Install `kconfig-frontends`
Get them here: http://ymorin.is-a-geek.org/projects/kconfig-frontends

Should be straightforvard `./configure, make, make install` procedure, in case of problems consult documentation here: https://bitbucket.org/patacongo/nuttx

## Configure
```
cd tools
./configure.sh stm32f3discovery/nsh
```

## Edit configuration
```
make menuconfig
```

- Under `Build Setup`, select `Linux` as a `Build Host Platform`

