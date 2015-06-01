This documents the specific steps needed to build a runnable rumprun unikernel using QEMU, an open source machine emulator and virtualizer. 
A more generic rumprun tutorial can be read [here.](https://github.com/rumpkernel/wiki/wiki/Repo:-rumprun)

The rumprun repository provides the rumprun unikernel for various platforms. Rumprun uses the drivers offered by rump kernels, adds a libc and an application environment on top, and provides a toolchain with which to build existing POSIX-y applications as rumprun unikernels.

Platforms currently support by rumprun are hw/x86 and Xen/x86+x64, with more being worked on. Platform support is modular with the maximal amount of code shared between platforms, and generally speaking only bootstrap code and glue to I/O devices and the clock are required for supporting a new platform.

# Building the component libraries 
Because we need 32bit, we must specify so, hence the ACLFLAGS=-m32. 

```
./build-rr.sh hw -- -F ACLFLAGS=-m32
```

# Building application binaries

todo