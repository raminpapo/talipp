# IBS.py

## File Metadata
- **Path**: `talipp/indicators/IBS.py`
- **Size**: 1233 bytes
- **Lines**: 39
- **Type**: .py

## Original Source

```python
from typing import List, Any

from talipp.indicator_util import has_valid_values
from talipp.indicators.Indicator import Indicator, InputModifierType
from talipp.input import SamplingPeriodType
from talipp.ohlcv import OHLCV


class IBS(Indicator):
    """Internal Bar Strength.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        input_values: List of input values.
        input_indicator: Input indicator.
        input_modifier: Input modifier.
        input_sampling: Input sampling type.
    """

    def __init__(self,
                 input_values: List[OHLCV] = None,
                 input_indicator: Indicator = None,
                 input_modifier: InputModifierType = None,
                 input_sampling: SamplingPeriodType = None):
        super().__init__(input_modifier=input_modifier,
                         input_sampling=input_sampling)

        self.initialize(input_values, input_indicator)

    def _calculate_new_value(self) -> Any:
        if not has_valid_values(self.input_values):
            return None

        candle: OHLCV = self.input_values[-1]
        return None if candle.high == candle.low else (candle.close - candle.low) / (candle.high - candle.low)

```

## High-Level Overview

This file is located at `talipp/indicators/IBS.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **IBS** (inherits from Indicator)

### Functions

- **_calculate_new_value**(self)

### Dependencies

- `from typing import List, Any`
- `from talipp.indicator_util import has_valid_values`
- `from talipp.indicators.Indicator import Indicator, InputModifierType`
- `from talipp.input import SamplingPeriodType`
- `from talipp.ohlcv import OHLCV`

### Documentation Strings

1. Internal Bar Strength.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        input_values: List of input values.
        input_indicator: Input indicator.
        i...

