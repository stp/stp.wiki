# With CryptoMiniSat4

## Compiling
Get CryptoMiniSat4 from [github](https://github.com/msoos/cryptominisat) and build it. In case you install it, it will be automatically detected by the STP build system the next time you configure it with `cmake`.

If you don't wish to install CryptoMiniSat4 you need to only build it and configure STP to find cryptominisat4 by giving it the directory where cryptominisat4 was built:

```
cmake -Dcryptominisat4_DIR=/home/username/cryptominisat/build
```

## Usage

```
stp --cryptominisat4 myproblem.cvc```