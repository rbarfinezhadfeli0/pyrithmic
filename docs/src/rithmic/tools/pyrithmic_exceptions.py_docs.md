# File Documentation: `src/rithmic/tools/pyrithmic_exceptions.py`

## Metadata
- **Path**: `src/rithmic/tools/pyrithmic_exceptions.py`
- **Type**: text
- **Size**: 1082 bytes
- **Lines**: 63
- **Words**: 52

## Original Source

```python


class PyRithmicException(Exception):
    pass


class EnvironmentNotConfiguredException(PyRithmicException):
    pass


class ConfigFileNotFoundException(PyRithmicException):
    pass


class RithmicCredentialPathNotSetException(PyRithmicException):
    pass


class WebsocketClosedException(PyRithmicException):
    pass


class MissingCustomCallback(PyRithmicException):
    pass


class CallbackIdNotFoundException(PyRithmicException):
    pass


class NoValidTradingAccountException(PyRithmicException):
    pass


class NoValidTradeRouteException(PyRithmicException):
    pass


class NoTradingConfigException(PyRithmicException):
    pass


class DuplicateOrderIdException(PyRithmicException):
    pass


class UncancellableOrderException(PyRithmicException):
    pass


class UnmodifiableOrderException(PyRithmicException):
    pass


class ReferenceDataUnavailableException(PyRithmicException):
    def __init__(self, message, request_id):
        super().__init__(message)
        self.request_id = request_id


class DownloadErrorException(PyRithmicException):
    pass

```

## High-Level Overview

Defines 15 class(es): PyRithmicException, EnvironmentNotConfiguredException, ConfigFileNotFoundException, RithmicCredentialPathNotSetException, WebsocketClosedException, MissingCustomCallback, CallbackIdNotFoundException, NoValidTradingAccountException, NoValidTradeRouteException, NoTradingConfigException, DuplicateOrderIdException, UncancellableOrderException, UnmodifiableOrderException, ReferenceDataUnavailableException, DownloadErrorException


## Detailed Walkthrough

### Code Structure

**Class `PyRithmicException`**

**Class `EnvironmentNotConfiguredException`**

**Class `ConfigFileNotFoundException`**

**Class `RithmicCredentialPathNotSetException`**

**Class `WebsocketClosedException`**

**Class `MissingCustomCallback`**

**Class `CallbackIdNotFoundException`**

**Class `NoValidTradingAccountException`**

**Class `NoValidTradeRouteException`**

**Class `NoTradingConfigException`**

**Class `DuplicateOrderIdException`**

**Class `UncancellableOrderException`**

**Class `UnmodifiableOrderException`**

**Class `ReferenceDataUnavailableException`**
- Methods: __init__

**Class `DownloadErrorException`**


## Usage Examples

```python
from src.rithmic.toolsrithmic_exceptions import *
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

