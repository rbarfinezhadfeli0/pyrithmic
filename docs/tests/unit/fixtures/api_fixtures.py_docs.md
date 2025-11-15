# File Documentation: `tests/unit/fixtures/api_fixtures.py`

## Metadata
- **Path**: `tests/unit/fixtures/api_fixtures.py`
- **Type**: text
- **Size**: 1075 bytes
- **Lines**: 33
- **Words**: 82

## Original Source

```python
from unittest import mock
from unittest.mock import AsyncMock

import pytest

from rithmic import RithmicEnvironment
from rithmic.interfaces.base import RithmicBaseApi
from rithmic import RithmicOrderApi
from rithmic import RithmicTickerApi


def set_ws_messages(ws_mock, send_msgs, recv_msgs):
    ws_mock.send.side_effect = send_msgs
    ws_mock.recv.side_effect = recv_msgs


@pytest.fixture()
def mocked_order_api_ws_mock():
    with mock.patch.object(RithmicBaseApi, '_get_websocket_connection') as mock_get_ws:
        ws_mock = AsyncMock()
        mock_get_ws.return_value = ws_mock
        order_api = RithmicOrderApi(env=None, callback_manager=None, loop=None, auto_connect=False)
        yield [order_api, ws_mock]


@pytest.fixture()
def mocked_ticker_api_ws_mock():
    with mock.patch.object(RithmicBaseApi, '_get_websocket_connection') as mock_get_ws:
        ws_mock = AsyncMock()
        mock_get_ws.return_value = ws_mock
        order_api = RithmicTickerApi(env=None, callback_manager=None, loop=None, auto_connect=False)
        yield [order_api, ws_mock]

```

## High-Level Overview

This Python module imports 7 package(s)/module(s).
Defines 3 function(s): set_ws_messages, mocked_order_api_ws_mock, mocked_ticker_api_ws_mock


## Detailed Walkthrough

### Code Structure

**Standalone Functions**

- `set_ws_messages(ws_mock, send_msgs, recv_msgs)`
- `mocked_order_api_ws_mock()`
- `mocked_ticker_api_ws_mock()`


## Usage Examples

```python
from tests.unit.fixtures.api_fixtures import *
# Use the classes and functions defined in this module
```


## Performance and Security Notes

No specific security or performance notes identified.


## Related Files

No related files identified.


## Testing

**How to run tests:**
```bash
pytest tests/
```

