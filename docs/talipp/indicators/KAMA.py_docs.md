# KAMA.py

## File Metadata
- **Path**: `talipp/indicators/KAMA.py`
- **Size**: 2462 bytes
- **Lines**: 70
- **Type**: .py

## Original Source

```python
from typing import List, Any

from talipp.indicator_util import has_valid_values
from talipp.indicators.Indicator import Indicator, InputModifierType
from talipp.input import SamplingPeriodType


class KAMA(Indicator):
    """Kaufman's Adaptive Moving Average.

    Input type: `float`

    Output type: `float`

    Args:
        period: Volatility period.
        fast_ema_constant_period: Fast [EMA][talipp.indicators.EMA] smoothing factor.
        slow_ema_constant_period: Slow [EMA][talipp.indicators.EMA] smoothing factor.
        input_values: List of input values.
        input_indicator: Input indicator.
        input_modifier: Input modifier.
        input_sampling: Input sampling type.
    """

    def __init__(self, period: int,
                 fast_ema_constant_period: int,
                 slow_ema_constant_period: int,
                 input_values: List[float] = None,
                 input_indicator: Indicator = None,
                 input_modifier: InputModifierType = None,
                 input_sampling: SamplingPeriodType = None):
        super().__init__(input_modifier=input_modifier,
                         input_sampling=input_sampling)

        self.period = period

        self.fast_smoothing_constant = 2.0 / (fast_ema_constant_period + 1)
        self.slow_smoothing_constant = 2.0 / (slow_ema_constant_period + 1)

        self.volatility = []
        self.add_managed_sequence(self.volatility)

        self.initialize(input_values, input_indicator)

    def _calculate_new_value(self) -> Any:
        if not has_valid_values(self.input_values, 2):
            return None

        self.volatility.append(abs(self.input_values[-1] - self.input_values[-2]))

        if not has_valid_values(self.volatility, self.period):
            return None

        volatility = sum(self.volatility[-self.period:])
        change = abs(self.input_values[-1] - self.input_values[-self.period - 1])

        if volatility != 0:
            efficiency_ratio = float(change) / volatility
        else:
            efficiency_ratio = 0

        smoothing_constant = (efficiency_ratio * (self.fast_smoothing_constant - self.slow_smoothing_constant) + self.slow_smoothing_constant)**2

        if not has_valid_values(self.output_values, 1):
            prev_kama = self.input_values[-2]
        else:
            prev_kama = self.output_values[-1]

        return prev_kama + smoothing_constant * (self.input_values[-1] - prev_kama)

```

## High-Level Overview

This file is located at `talipp/indicators/KAMA.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **KAMA** (inherits from Indicator)

### Functions

- **_calculate_new_value**(self)

### Dependencies

- `from typing import List, Any`
- `from talipp.indicator_util import has_valid_values`
- `from talipp.indicators.Indicator import Indicator, InputModifierType`
- `from talipp.input import SamplingPeriodType`

### Documentation Strings

1. Kaufman's Adaptive Moving Average.

    Input type: `float`

    Output type: `float`

    Args:
        period: Volatility period.
        fast_ema_constant_period: Fast [EMA][talipp.indicators.EMA] ...

