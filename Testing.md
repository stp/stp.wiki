# Introduction
STP currently supports the following types of tests

* Tests that use query files (i.e. ``smt``, ``smt2`` and ``cvc`` files) to drive the ``stp`` binary and check the tool's output. These are driven using the [lit](https://pypi.python.org/pypi/lit) and [OutputCheck](https://github.com/stp/OutputCheck) tools. We refer to these as query file tests.
* Tests that use STP's API and are checked using the GoogleTest framework and driven using lit. We refer to these as unit tests.

# Getting started

We depend on various external tools to do testing. Firstly you should install python. Secondly you should initialise STP's git submodules to get the GoogleTest and OutputCheck code.

```
$ cd /path/stp/src
$ git submodule init
$ git submodule update
```

Now you need to install the lit tool which is available from [PyPi](https://pypi.python.org/pypi). An easy way to install the tool is using the ``pip`` tool.

```
$ pip install lit
```

If you don't have root access to your machine you could use the [virtualenv](http://www.virtualenv.org/en/latest/) tool to install lit in a local python environment.

## CMake options

There are various CMake options that allow control over testing. You can easily configure these by...

* When configuring for the first time use the ``cmake-gui`` or ``ccmake`` tool.
* If you've already configured/built previously by running ``make edit_cache`` or ``ninja edit_cache`` in the build directory (this assumes you used the ``cmake-gui`` or ``ccmake`` tool when you first built).

At the time of writing the following options are available

* ``ENABLE_TESTING`` - If enabled other testing options will be available
* ``LIT_TOOL`` - Path to the ``lit`` executable (you shouldn't need to modify this normally)
* ``PYTHON_EXECUTABLE`` - Path to the python executable to use for testing programs. If you used ``virtualenv`` to install ``lit`` you should ensure that this CMake variable is set to the path to the ``virtualenv`` python executable. This will happen automatically if you used the virtualenv ``activate`` script before configuring.
* ``TEST_APIS`` - If enabled the tests available under ``tests/api`` will become available.
* ``TEST_C_API`` - If enabled the C API unit tests will be available for building/testing.
* ``TEST_QUERY_FILES`` - If enabled the query file tests will be available for testing.
* ``USE_VALGRIND`` - If enabled Valgrind will be used for unit tests.

## Running tests

To attempt to run all tests from the build directory (assuming you are using the Makefile generated build system) run

```
$ make check
```
Note if any tests fail other test suites will not execute (unless you pass the ``-i`` flag to make).

## Notes for Query file tests

When using the ``lit`` tool to run query file tests it is possible to pass various handy parameters.

```
$ lit --param=solver=/path/to/solver .
```

This will change the solver from STP to a solver of your choice

```
$ lit --param=solver_params="-flag1 -flag2 -flag3" .
```

This will pass additional flags to the solver
## Individual test suites

### Query file tests
To run the query file tests run
```
$ make query-file-tests
```

to run directly using ``lit`` run

```
$ cd /path/to/stp/build/
$ lit tests/query-files
```

### C API tests

To run and build the C-api tests run
```
$ make C-api-tests
```

## Individual tests

### Query file tests

When running the query file tests the lit tool gives you the ability to easily run a subset of tests. For example say you are in the ``tests/query-files`` directory. You can do the following

```
$ lit -v misc-tests/ unit_test/alwaysTrue.smt2
```

This will run all tests under the ``tests/misc-tests`` folder and run the ``unit_test/alwaysTrue.smt2`` test.

### Unit tests

The unit tests are built as standalone executables so individual tests can be executed by just running their executables.

For example for the C API tests the built tests can be found in ``tests/api/C`` in the build directory.

## Writing tests

## Query file tests

You should take a look the existing tests and at the [lit](http://llvm.org/docs/CommandGuide/lit.html), [LLVM testing](http://llvm.org/docs/TestingGuide.html#writing-new-regression-tests) and [OutputCheck](https://github.com/stp/OutputCheck/blob/master/README.md) documentation.

## Unit tests

You should take a look at some existing testsand read the [GoogleTest documentation](https://code.google.com/p/googletest/wiki/Documentation).

