[На русском 🇷🇺](README_RUS.md)

# Matrix Library

A C library that provides a small, explicit API for dynamic matrices.

**Built:** August 31–September 12, 2024.

The library centralizes common matrix operations and their validation. A caller receives a result or a clear error code instead of reimplementing allocation, dimension checks and linear-algebra routines.

## Implementation highlights

- A matrix stores dimensions and a dynamically allocated `double **`.
- Creation and removal are exposed through one ownership API.
- Every operation validates dimensions and matrix state.
- Equality uses an epsilon instead of exact floating-point comparison.
- Matrix multiplication uses the standard row-by-column algorithm.
- Determinants are calculated recursively with Laplace expansion.
- Cofactors and the determinant are reused to build the inverse matrix.
- Error codes distinguish an invalid matrix from an impossible calculation.

Supported operations: create, remove, compare, add, subtract, multiply, transpose, determinant, cofactors and inverse.

## Build and test

```bash
make
make test
make gcov_report
```

The static library is created at `bin/s21_matrix.a`.

```c
#include "src/s21_matrix.h"
```

```bash
gcc example.c bin/s21_matrix.a -lm -o example
```

Tests use Check and are generated from `tests/in`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
