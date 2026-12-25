# nathan-caseyrth-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m nathan_caseyrth_kit.cli --help
```

```python
from nathan_caseyrth_kit.core import NathanCaseyrthTool

tool = NathanCaseyrthTool()
print(tool)
```

## Layout

```
nathan_caseyrth_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 nathan-caseyrth
