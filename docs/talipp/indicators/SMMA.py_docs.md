# SMMA.py

## File Metadata
- **Path**: `talipp/indicators/SMMA.py`
- **Size**: 1359 bytes
- **Lines**: 41
- **Type**: .py

## Original Source

```python
from typing import List, Any

from talipp.indicator_util import has_valid_values
from talipp.indicators.Indicator import Indicator, InputModifierType
from talipp.input import SamplingPeriodType


class SMMA(Indicator):
    """Smoothed Moving Average

    Input type: `float`

    Output type: `float`

    Args:
        period: Period.
        input_values: List of input values.
        input_indicator: Input indicator.
        input_modifier: Input modifier.
        input_sampling: Input sampling type.
    """
    def __init__(self, period: int,
                 input_values: List[float] = None,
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
        elif has_valid_values(self.input_values, self.period, exact=True):
            return float(sum(self.input_values)) / self.period
        else:
            return (self.output_values[-1] * (self.period - 1) + self.input_values[-1]) / self.period

```

## High-Level Overview

This file is located at `talipp/indicators/SMMA.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **SMMA** (inherits from Indicator)

### Functions

- **_calculate_new_value**(self)

### Dependencies

- `from typing import List, Any`
- `from talipp.indicator_util import has_valid_values`
- `from talipp.indicators.Indicator import Indicator, InputModifierType`
- `from talipp.input import SamplingPeriodType`

### Documentation Strings

1. Smoothed Moving Average

    Input type: `float`

    Output type: `float`

    Args:
        period: Period.
        input_values: List of input values.
        input_indicator: Input indicator.
    ...

