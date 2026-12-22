# ShowSys

[![Test](https://github.com/NatLee/show-system-info/actions/workflows/test.yml/badge.svg)](https://github.com/NatLee/show-system-info/actions/workflows/test.yml)
[![Release](https://github.com/NatLee/show-system-info/actions/workflows/release.yml/badge.svg)](https://github.com/NatLee/show-system-info/actions/workflows/release.yml)
[![PyPI](https://img.shields.io/pypi/v/ShowSys)](https://pypi.org/project/ShowSys/)
[![Python](https://img.shields.io/pypi/pyversions/ShowSys)](https://pypi.org/project/ShowSys/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**"What is this machine?" in one command.** ShowSys prints the operating system, CPU, memory, swap, network, disks, sensors, the busiest processes and NVIDIA GPUs, as text you can read or JSON your scripts can use.

<p align="center">
  <img src="https://raw.githubusercontent.com/NatLee/show-system-info/main/docs/images/showsys.png" alt="showsys prints the system, memory and swap summary" width="440">
</p>

- **One command, three systems**: works the same on Linux, Windows and macOS.
- **Doesn't fall over**: when the OS doesn't report something, it says `N/A` instead of crashing.
- **Live mode**: CPU, memory, network and disk rates, one line per second.
- **Good for scripts**: every section as JSON, with plain numbers and proper exit codes.
- **Usable from Python**: typed records, with type hints your editor knows.

## Install

```bash
pip install showsys
```

Optional, for NVIDIA GPUs (`--gpu`):

```bash
pip install "showsys[gpu]"
```

ShowSys needs Python 3.7 or newer. The only dependencies are [psutil](https://github.com/giampaolo/psutil)
and [py-cpuinfo](https://github.com/workhorsy/py-cpuinfo); the `gpu` extra adds NVIDIA's
[nvidia-ml-py](https://pypi.org/project/nvidia-ml-py/).

> JSON, live mode, disks, sensors, top processes and GPUs need ShowSys 1.1.0 or newer (`pip install -U showsys`).

## Quick start

```bash
showsys              # summary: system, memory and swap
showsys -d           # details: adds boot time, CPU and network
showsys --all        # everything, including disks, sensors, top processes and GPUs
showsys --json       # the summary as JSON
showsys --watch      # live CPU, memory, network and disk rates, every second (Ctrl+C to stop)
```

![showsys --top, --watch and --gpu](https://raw.githubusercontent.com/NatLee/show-system-info/main/docs/images/live.png)

And from Python:

```python
import showsys

data = showsys.collect('cpu', 'memory')   # no names: every section
print(data['cpu']['usage_percent'], data['memory']['percent'])
```

## Documentation

| Document | What's in it |
|---|---|
| [Command line and JSON](https://github.com/NatLee/show-system-info/blob/main/docs/cli.md) | Every option, exit codes, live mode, what the JSON looks like |
| [Python API](https://github.com/NatLee/show-system-info/blob/main/docs/python-api.md) | `collect()`, the `get_*()` functions and the original `ShowSys` class |
| [What each system reports](https://github.com/NatLee/show-system-info/blob/main/docs/platforms.md) | What `N/A` means on Linux, Windows and macOS, and which IP address is shown |
| [Development](https://github.com/NatLee/show-system-info/blob/main/docs/development.md) | Tests, type checks and code layout |

## License

[MIT](LICENSE)
