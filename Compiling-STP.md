## Compiling STP

Prerequisites:
* cmake
* recent version of a C++ and C compiler such as gcc and g++
* boost program_options libraries and development headers
* in case you want to run tests, see [this](https://github.com/stp/stp/wiki/Testing) wiki page

If you are using Debian or a derivative Linux system such as Ubuntu, you can try:
```
$ sudo apt-get install cmake gcc g++ libboost-all-dev
```

Quick build&install:
```
$ git clone https://github.com/stp/stp.git
$ cd stp
$ mkdir build
$ cd build
$ cmake ..
$ make
$ sudo make install
```

### Usage
```
stp myproblem.cvc
```

## Compiling with CryptoMiniSat4

* Get CryptoMiniSat4 from [github](https://github.com/msoos/cryptominisat) and build it
* If you install it, it will be automatically detected by the STP build system the next time you configure it with cmake (as per above).
* If you don't want to install it, configure STP to find CryptoMiniSat4 by giving it the `-Dcryptominisat4_DIR=/home/username/my_cryptominisat_dir/build` flag

### Usage
```
stp --cryptominisat4 myproblem.cvc
```