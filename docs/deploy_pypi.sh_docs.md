# deploy_pypi.sh

## File Metadata
- **Path**: `deploy_pypi.sh`
- **Size**: 81 bytes
- **Lines**: 5
- **Type**: .sh

## Original Source

```bash
#!/bin/bash

rm -rf dist/*
python3 setup.py sdist bdist_wheel
twine upload dist/*
```

## High-Level Overview

This file is located at `deploy_pypi.sh` in the repository structure.

## File Analysis

- Total lines: 5
- Non-empty lines: 4
