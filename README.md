# christine-gordonetc-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m christine_gordonetc_kit.cli --help
```

```python
from christine_gordonetc_kit.core import ChristineGordonetcTool

tool = ChristineGordonetcTool()
print(tool)
```

## Layout

```
christine_gordonetc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 christine-gordonetc
