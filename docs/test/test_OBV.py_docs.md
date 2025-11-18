# test_OBV.py

## File Metadata
- **Path**: `test/test_OBV.py`
- **Size**: 794 bytes
- **Lines**: 33
- **Type**: .py

## Original Source

```python
import unittest

from talipp.indicators import OBV

from TalippTest import TalippTest


class Test(TalippTest):
    def setUp(self) -> None:
        self.input_values = list(TalippTest.OHLCV_TMPL)

    def test_init(self):
        ind = OBV(self.input_values)

        print(ind)

        self.assertAlmostEqual(ind[-3], 665.899999, places = 5)
        self.assertAlmostEqual(ind[-2], 617.609999, places = 5)
        self.assertAlmostEqual(ind[-1], 535.949999, places = 5)

    def test_update(self):
        self.assertIndicatorUpdate(OBV(self.input_values))

    def test_delete(self):
        self.assertIndicatorDelete(OBV(self.input_values))

    def test_purge_oldest(self):
        self.assertIndicatorPurgeOldest(OBV(self.input_values))


if __name__ == '__main__':
    unittest.main()

```

## High-Level Overview

This file is located at `test/test_OBV.py` in the repository structure.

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
- `from talipp.indicators import OBV`
- `from TalippTest import TalippTest`
