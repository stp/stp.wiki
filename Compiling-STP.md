Packages are available at the [Ubuntu PPA](https://launchpad.net/~simple-theorem-prover/+archive/ubuntu/ppa/+packages). For building or using the re-built package you will need:

* cmake (>= 2.8.8)
* recent version of a C++ and C compiler such as gcc and g++
* boost library's 'program options'
* boost library's 'system'
* bison
* flex
* perl
* python
* in case you want to run tests, see [this](https://github.com/stp/stp/wiki/Testing) wiki page

If you are using Debian or a derivative Linux system such as Ubuntu, you can try:
```
$ sudo apt-get install cmake gcc g++ libboost-all-dev bison flex python perl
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