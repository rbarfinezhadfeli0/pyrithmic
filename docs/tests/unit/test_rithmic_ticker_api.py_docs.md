# File Documentation: `tests/unit/test_rithmic_ticker_api.py`

## Metadata
- **Path**: `tests/unit/test_rithmic_ticker_api.py`
- **Type**: text
- **Size**: 552 bytes
- **Lines**: 13
- **Words**: 37

## Original Source

```python
from rithmic import RithmicTickerApi
from tests.unit.fixtures.api_fixtures import mocked_ticker_api_ws_mock as ticker_api_ws_mock, set_ws_messages
from tests.unit.fixtures.mocked_messages import BASE_SEND, BASE_RECV


def test_order_api_login(ticker_api_ws_mock):
    ticker_api, ws_mock = ticker_api_ws_mock
    assert isinstance(ticker_api, RithmicTickerApi)
    set_ws_messages(ws_mock, BASE_SEND, BASE_RECV)
    ticker_api.connect_and_login()
    assert ticker_api.streams_consuming_count == 0
    assert ticker_api.consuming_subscription is False

```

## High-Level Overview

This Python module imports 3 package(s)/module(s).
Defines 1 function(s): test_order_api_login


## Detailed Walkthrough

### Code Structure

**Standalone Functions**

- `test_order_api_login(ticker_api_ws_mock)`


## Usage Examples

```python
from tests.unit.test_rithmic_ticker_api import *
# Use the classes and functions defined in this module
```


## Performance and Security Notes

No specific security or performance notes identified.


## Related Files

- [`tests/unit/fixtures/api_fixtures.py`](..//unit/fixtures/api_fixtures.py)
- [`tests/unit/fixtures/mocked_messages.py`](..//unit/fixtures/mocked_messages.py)


## Testing

**How to run tests:**
```bash
pytest tests/
```

