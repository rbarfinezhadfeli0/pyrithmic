# File Documentation: `src/rithmic/tools/general.py`

## Metadata
- **Path**: `src/rithmic/tools/general.py`
- **Type**: text
- **Size**: 1688 bytes
- **Lines**: 60
- **Words**: 182

## Original Source

```python
import enum
import os
from datetime import datetime as dt, date, timedelta
from pathlib import Path

import pytz
from operator import itemgetter

from pandas import DataFrame

from rithmic.tools.pyrithmic_exceptions import RithmicCredentialPathNotSetException


def dict_destructure(input_dict, keys: list):
    missing_keys = [k for k in keys if k not in input_dict.keys()]
    if len(missing_keys) > 0:
        raise KeyError('Not all keys present')
    return itemgetter(*keys)(input_dict)


def get_utc_now():
    return dt.now(tz=pytz.UTC)


def is_datetime_utc(input_datetime: dt) -> bool:
    """Return True if datetime is TZ aware and UTC"""
    if input_datetime.tzinfo is not None:
        return input_datetime.tzinfo == pytz.utc
    return False


def get_credentials_path():
    if 'RITHMIC_CREDENTIALS_PATH' not in os.environ:
        raise RithmicCredentialPathNotSetException('Require OS Environment RITHMIC_CREDENTIALS_PATH with path location of credential ini files')
    return Path(os.environ['RITHMIC_CREDENTIALS_PATH'])


def set_index_no_name(df: DataFrame, column_name: str, drop: bool = False) -> DataFrame:
    df = df.set_index(df[column_name], drop=drop)
    df = df.rename_axis(index=None)
    return df


class DayOfWeek(enum.Enum):
    MONDAY = 0
    TUESDAY = 1
    WEDNESDAY = 2
    THURSDAY = 3
    FRIDAY = 4
    SATURDAY = 5
    SUNDAY = 6


def find_nearest_day_of_week(input_date: date, day_of_week: DayOfWeek, backwards: bool = True):
    cycle_move = -1 if backwards else 1
    new_date = input_date - timedelta(days=1)
    while new_date.weekday() != day_of_week.value:
        new_date = new_date + timedelta(days=cycle_move)
    return new_date

```

## High-Level Overview

This Python module imports 8 package(s)/module(s).
Defines 1 class(es): DayOfWeek
Defines 6 function(s): dict_destructure, get_utc_now, is_datetime_utc, get_credentials_path, set_index_no_name, find_nearest_day_of_week


## Detailed Walkthrough

### Code Structure

**Class `DayOfWeek`**
- Methods: find_nearest_day_of_week

**Standalone Functions**

- `dict_destructure(input_dict, keys: list)`
- `get_utc_now()`
- `is_datetime_utc(input_datetime: dt)`
- `get_credentials_path()`
- `set_index_no_name(df: DataFrame, column_name: str, drop: bool = False)`
- `find_nearest_day_of_week(input_date: date, day_of_week: DayOfWeek, backwards: bool = True)`


## Usage Examples

```python
from src.rithmic.tools.general import *
# Use the classes and functions defined in this module
```


## Performance and Security Notes

🔒 **Security**: Contains credential-related code - ensure proper handling.


## Related Files

No related files identified.


## Testing

No dedicated test files found.

**How to run tests:**
```bash
pytest tests/
```

