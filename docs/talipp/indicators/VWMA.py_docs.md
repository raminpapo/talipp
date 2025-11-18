# VWMA.py

## File Metadata
- **Path**: `talipp/indicators/VWMA.py`
- **Size**: 1386 bytes
- **Lines**: 47
- **Type**: .py

## Original Source

```python
from typing import List, Any

from talipp.indicator_util import has_valid_values
from talipp.indicators.Indicator import Indicator, InputModifierType
from talipp.input import SamplingPeriodType
from talipp.ohlcv import OHLCV


class VWMA(Indicator):
    """Volume Weighted Moving Average.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        period: Period.
        input_values: List of input values.
        input_indicator: Input indicator.
        input_modifier: Input modifier.
        input_sampling: Input sampling type.
    """

    def __init__(self, period: int,
                 input_values: List[OHLCV] = None,
                 input_indicator: Indicator = None,
                 input_modifier: InputModifierType = None,
                 input_sampling: SamplingPeriodType = None):
        super().__init__(input_modifier=input_modifier,
                         input_sampling=input_sampling)

        self.period = period

        self.initialize(input_values, input_indicator)

    def _calculate_new_value(self) -> Any:
        if not has_valid_values(self.input_values, self.period):
            return None
        else:
            s = 0.0
            v = 0.0
            for value in self.input_values[-self.period:]:
                s += value.close * value.volume
                v += value.volume

            return s / v

```

## High-Level Overview

This file is located at `talipp/indicators/VWMA.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **VWMA** (inherits from Indicator)

### Functions

- **_calculate_new_value**(self)

### Dependencies

- `from typing import List, Any`
- `from talipp.indicator_util import has_valid_values`
- `from talipp.indicators.Indicator import Indicator, InputModifierType`
- `from talipp.input import SamplingPeriodType`
- `from talipp.ohlcv import OHLCV`

### Documentation Strings

1. Volume Weighted Moving Average.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        period: Period.
        input_values: List of input values.
        input_indi...

