# File Documentation: `tox.ini`

## Metadata
- **Path**: `tox.ini`
- **Type**: text
- **Size**: 282 bytes
- **Lines**: 14
- **Words**: 30

## Original Source

```ini
[tox]
envlist = py{36,37,38,39}
minversion = 3.3.0
isolated_build = true

[testenv]
deps =
    check-manifest >= 0.42
    pytest
commands =
    check-manifest --ignore 'tox.ini,tests/**,.editorconfig,vscode.env,.vscode/**'
    python setup.py check -m -s
    pytest tests {posargs}

```

## High-Level Overview

This is a configuration file.


## Detailed Walkthrough

Detailed analysis:

- Total lines: 14
- Total characters: 282
- Average line length: 20.1 characters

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

