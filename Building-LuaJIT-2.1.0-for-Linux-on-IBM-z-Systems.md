## Building LuaJIT 2.1.0 for Linux on IBM z/Systems (experimental)

*Please note: the LuaJIT port to Linux on IBM z/Systems is incomplete and should be considered experimental at this time.*

For more information about the LuaJIT project please visit: http://luajit.org/.

### Pre-requisites

LuaJIT 2.1.0 for Linux on IBM z/Systems has been successfully built on the following operating systems:

* RHEL 6.5 and 7.2
* SLES 11 SP3 and 12 SP1
* Ubuntu 16.04

You will also need to have the standard C development tools (gcc, make, etc.) installed.

### Building

LuaJIT is built using make. Issuing the following commands will build the luajit binary with the default options:

```
$ git clone https://github.com/linux-on-ibm-z/LuaJIT --branch v2.1
$ cd LuaJIT
$ make
```

### Installing

The luajit binary exists at this point and can be run by executing `./src/luajit`. If you wish to install it issue these commands:

```
$ sudo make install
$ ln -sf luajit-2.1.0-beta2 /usr/local/bin/luajit
```

### Testing

The test suite provided by the LuaJIT project is currently work in progress and is not comprehensive. With that said you can try running it by issuing the following commands:

```
$ cd .. # To leave the LuaJIT directory.
$ git clone https://github.com/LuaJIT/LuaJIT-test-cleanup
$ cd LuaJIT-test-cleanup/test
$ ../../LuaJIT/src/luajit test.lua
```

### Known limitations

LuaJIT 2.1.0 for Linux on IBM z/Systems does not currently support the following LuaJIT features:

* JIT compilation (i.e. interpreter only).
* FFI callbacks (these require JIT compilation).
* Single number type mode (i.e. dual number type mode only).
* 32-bit garbage collector (i.e. 64-bit garbage collector only).