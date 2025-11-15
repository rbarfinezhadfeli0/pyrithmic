# File Documentation: `src/rithmic/tools/meta.py`

## Metadata
- **Path**: `src/rithmic/tools/meta.py`
- **Type**: text
- **Size**: 157 bytes
- **Lines**: 11
- **Words**: 17

## Original Source

```python
import enum


class ApiType(enum.Enum):
    ORDER = 'ORDER'
    TICKER = 'TICKER'
    HISTORY = 'HISTORY'

    def __repr__(self):
        return self.value

```

## High-Level Overview

This Python module imports 1 package(s)/module(s).
Defines 1 class(es): ApiType


## Detailed Walkthrough

### Code Structure

**Class `ApiType`**
- Methods: __repr__


## Usage Examples

```python
from src.rithmic.tools.meta import *
# Use the classes and functions defined in this module
```


## Performance and Security Notes

No specific security or performance notes identified.


## Related Files

No related files identified.


## Testing

No dedicated test files found.

**How to run tests:**
```bash
pytest tests/
```

