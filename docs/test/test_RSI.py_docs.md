# test_RSI.py

## File Metadata
- **Path**: `test/test_RSI.py`
- **Size**: 807 bytes
- **Lines**: 33
- **Type**: .py

## Original Source

```python
import unittest

from talipp.indicators import RSI

from TalippTest import TalippTest


class Test(TalippTest):
    def setUp(self) -> None:
        self.input_values = list(TalippTest.CLOSE_TMPL)

    def test_init(self):
        ind = RSI(20, self.input_values)

        print(ind)

        self.assertAlmostEqual(ind[-3], 57.880437, places = 5)
        self.assertAlmostEqual(ind[-2], 55.153392, places = 5)
        self.assertAlmostEqual(ind[-1], 53.459494, places = 5)

    def test_update(self):
        self.assertIndicatorUpdate(RSI(10, self.input_values))

    def test_delete(self):
        self.assertIndicatorDelete(RSI(10, self.input_values))

    def test_purge_oldest(self):
        self.assertIndicatorPurgeOldest(RSI(10, self.input_values))


if __name__ == '__main__':
    unittest.main()

```

## High-Level Overview

This file is located at `test/test_RSI.py` in the repository structure.

## Detailed Python Analysis

### Classes

- **Test** (inherits from TalippTest)

### Functions

- **setUp**(self)
- **test_init**(self)
- **test_update**(self)
- **test_delete**(self)
- **test_purge_oldest**(self)

### Dependencies

- `import unittest`
- `from talipp.indicators import RSI`
- `from TalippTest import TalippTest`
