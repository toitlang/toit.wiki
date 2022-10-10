Tips and tricks on how to debug code related to the Toit framework.

## Running Specific Tests
One can run individual test using the `ctest` command:
```
cd build/host
ctest --verbose -R test_name
```
`ctest` does some matching, so the test name doesn't need to be complete.

The `--verbose` flag also gives the full command line that was used to run the command.
Note that some tests require to be run from specific locations. Generally, we only have two important locations, though: the root of the checkout, or the directory the test is in.

Tests are discovered by CMake with a glob. New tests are only discovered if cmake is rerun.
You can force a cmake regeneration with `make rebuild-cmake` (but a lot of other make targets will automatically do that too).

## GDB
Compile the Toit executable with `-O0` and in debug mode:
```
rm -rf build
LOCAL_CXXFLAGS="-O0" make BUILD_TYPE=Debug
```

By default the compiler is run with `fork` (to release its memory when it's done). You can avoid that by running with the `-Xno_fork` flag:
```
gdb --args build/host/sdk/bin/toit.run -Xno_fork hello.toit
```

## Valgrind
Valgrind is great at detecting some of the typical C++ mistakes (uninitialized memory and such). It can also detect memory leaks.

It is recommended to compile the Toit executables in debug mode (see the GDB section).

Since the compiler does not release memory (it is a short-running process and relies on fork to clean everything up), that can introduce a lot of false positives. When looking for memory leaks, it is recommend to start from snapshots so that the compiler isn't invoked.

```
build/host/sdk/bin/toit.compiler -w out.snapshot hello.toit
valgrind build/host/sdk/bin/toit.run out.snapshot
```