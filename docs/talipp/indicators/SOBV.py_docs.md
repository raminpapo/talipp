# SOBV.py

## File Metadata
- **Path**: `talipp/indicators/SOBV.py`
- **Size**: 1338 bytes
- **Lines**: 45
- **Type**: .py

## Original Source

```python
from typing import List, Any

from talipp.indicator_util import has_valid_values
from talipp.indicators.Indicator import Indicator, InputModifierType
from talipp.indicators.OBV import OBV
from talipp.input import SamplingPeriodType
from talipp.ohlcv import OHLCV


class SOBV(Indicator):
    """Smoothed On Balance Volume.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        period: Moving average period.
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

        self.obv = OBV()
        self.add_sub_indicator(self.obv)

        self.initialize(input_values, input_indicator)

    def _calculate_new_value(self) -> Any:
        if not has_valid_values(self.obv, self.period):
            return None

        return sum(self.obv[-self.period:]) / float(self.period)

```

## High-Level Overview

This file is located at `talipp/indicators/SOBV.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **SOBV** (inherits from Indicator)

### Functions

- **_calculate_new_value**(self)

### Dependencies

- `from typing import List, Any`
- `from talipp.indicator_util import has_valid_values`
- `from talipp.indicators.Indicator import Indicator, InputModifierType`
- `from talipp.indicators.OBV import OBV`
- `from talipp.input import SamplingPeriodType`
- `from talipp.ohlcv import OHLCV`

### Documentation Strings

1. Smoothed On Balance Volume.

    Input type: [OHLCV][talipp.ohlcv.OHLCV]

    Output type: `float`

    Args:
        period: Moving average period.
        input_values: List of input values.
       ...

