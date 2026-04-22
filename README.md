# Project Name

## Directory Structure

```
.
├── src/
│   └── <prog_name>/
│       └── c/          # C source files + Makefile
├── tests/
│   ├── setup_test_env.sh
│   ├── init.sh
│   └── <prog_name>/    # Test scripts per program
```

## Source Code

Each program's source code is located in `src/<prog_name>/`.

### C Version

The C directory for each program is self-contained - all files needed to compile the program are within their respective directory.

To build the C version of a program:

```bash
cd src/<prog_name>/c/
make
```

This will produce an executable named `<prog_name>` in that directory.

## Tests

All test scripts are in the `tests/` directory. The `tests/init.sh` script defines common functions shared across test scripts. Test cases for each program are located in `tests/<prog_name>/`.

### Setup (run once)

Before running any tests, source the test environment setup script from the project root:

```bash
. tests/setup_test_env.sh
```

### Running Tests

Tests must be run from the **project root directory**. You must supply the path to the directory containing the executable to test.

**Example** - run a test for the C version of `cat`:

```bash
./tests/cat/cat-E.sh ./src/cat/c
```

> **Note:** Make sure the program is built before running its tests.