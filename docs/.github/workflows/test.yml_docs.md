# File Documentation: `.github/workflows/test.yml`

## Metadata
- **Path**: `.github/workflows/test.yml`
- **Type**: text
- **Size**: 583 bytes
- **Lines**: 31
- **Words**: 71

## Original Source

```yaml
name: Test

on:
  push:
    branches:
      - main
      - master
  pull_request:
    branches:
      - main
      - master

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python: [3.6, 3.7, 3.8, 3.9]

    steps:
      - uses: actions/checkout@v2
      - name: Setup Python
        uses: actions/setup-python@v2
        with:
          python-version: ${{ matrix.python }}
      - name: Install Tox and any other packages
        run: pip install tox
      - name: Run Tox
        # Run tox using the version of Python in `PATH`
        run: tox -e py

```

## High-Level Overview

This is a configuration file.


## Detailed Walkthrough

Detailed analysis:

- Total lines: 31
- Total characters: 583
- Average line length: 18.8 characters

## Usage Examples

No specific usage examples available.


## Performance and Security Notes

No specific security or performance notes identified.


## Related Files

No related files identified.


## Testing

**How to run tests:**
```bash
pytest tests/
```

