[Back to the README](../README.md)

# Development

```bash
git clone https://github.com/NatLee/show-system-info.git
cd show-system-info
pip install -e ".[test]"
pytest
```

- `tox -e py` also checks that the source distribution contains every tracked file.
- `pip install mypy types-psutil` and then `mypy src/showsys` checks the type hints (strict; settings in `setup.cfg`).

How the code is laid out:

| File | Does |
|---|---|
| `src/showsys/models.py` | The records (dataclasses) and their units |
| `src/showsys/collectors.py` | Reads the system into records: `get_*()`, `collect()` |
| `src/showsys/render.py` | Turns records into text, including the original `ShowSys` format |
| `src/showsys/live.py` | `watch()` for `--watch` |
| `src/showsys/showsys.py` | The original `ShowSys` class |
| `src/showsys/cli.py` | The `showsys` command |

The tests replace every system call with a fake machine (`tests/fakes.py`), so they can compare
output character by character. `tests/test_output_format.py` pins the text of every option from
version 1.0; if it fails, a change would break someone's script.
