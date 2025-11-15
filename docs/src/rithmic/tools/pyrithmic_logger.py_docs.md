# File Documentation: `src/rithmic/tools/pyrithmic_logger.py`

## Metadata
- **Path**: `src/rithmic/tools/pyrithmic_logger.py`
- **Type**: text
- **Size**: 405 bytes
- **Lines**: 17
- **Words**: 21

## Original Source

```python
import logging


logger = logging.getLogger(__name__)


def get_log_format():
    log_format = logging.Formatter('%(asctime)s-%(levelname)s-%(message)s')
    return log_format


def configure_logging(logger_obj, level=logging.DEBUG):
    console_handler = logging.StreamHandler()
    console_handler.setFormatter(get_log_format())
    logger_obj.setLevel(level)
    logger_obj.addHandler(console_handler)

```

## High-Level Overview

This Python module imports 1 package(s)/module(s).
Defines 2 function(s): get_log_format, configure_logging


## Detailed Walkthrough

### Code Structure

**Standalone Functions**

- `get_log_format()`
- `configure_logging(logger_obj, level=logging.DEBUG)`


## Usage Examples

```python
from src.rithmic.toolsrithmic_logger import *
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

