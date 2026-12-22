[Back to the README](../README.md)

# Python API

Everything marked *1.1* needs ShowSys 1.1.0 or newer (`pip install -U showsys`).

## Numbers: `collect()` and the `get_*()` functions *1.1*

`collect()` returns the same data as `--json`, as dicts:

```python
import showsys

data = showsys.collect('cpu', 'memory')   # no names: every section
print(data['cpu']['usage_percent'], data['memory']['percent'])
```

Each section also has a function that returns a typed record (a dataclass with `to_dict()`):

```python
import showsys

cpu = showsys.get_cpu(interval=0.5)        # measure usage over half a second
print(cpu.logical_cores, cpu.freq_current_mhz, cpu.usage_percent)

for process in showsys.get_processes(limit=3, sort_by='memory'):
    print(process.pid, process.name, process.memory_rss)

for rates in showsys.watch(interval=1, count=3):
    print(rates.cpu_percent, rates.net_recv_per_sec)
```

| Function | Returns |
|---|---|
| `get_system()` | OS, host name, CPU name, IP and MAC address, Python version |
| `get_boot()` | Boot time, as a timestamp and in ISO 8601, and the uptime |
| `get_cpu(interval=1.0)` | Core counts, frequencies, usage per core and in total, load average (Unix) |
| `get_memory()`, `get_swap()` | Totals and use, in bytes |
| `get_network()` | Interfaces with IPv4, IPv6 and MAC addresses, link state, speed and MTU; bytes sent and received |
| `get_disks()` | Partitions with their usage; bytes read and written |
| `get_sensors()` | Temperatures, fans and battery |
| `get_processes(limit=5, sort_by='cpu', interval=1.0)` | The busiest processes |
| `get_gpus()` | NVIDIA GPUs, or `None` without the `gpu` extra or an NVIDIA driver |
| `collect(*sections, interval=1.0, top=5, sort_by='cpu')` | Several sections as JSON-ready dicts |
| `watch(interval=1.0, count=None)` | A live reading every `interval` seconds |

The package ships type hints (`py.typed`), so your editor and mypy know every field.

## Display strings: `ShowSys`

The original API is still here and prints exactly what it always did:

```python
from showsys import ShowSys

sysinfo = ShowSys()
sysinfo.info()
```

`info()` prints a summary (system, memory and swap) and `detail_info()` prints everything that `-d`
shows. Both also return the text; pass `show=False` to get the text without printing it.

These methods return dicts of display strings: `system_information()`, `boot_time()`, `cpu_info()`,
`memory_info()`, `swap_info()`, `network_info()` and `disk_info()`. For example:

```python
from showsys import ShowSys

sysinfo = ShowSys()
print(sysinfo.cpu_info())
```

```python
{
    'Physical cores': 12,
    'Total cores': 20,
    'Max Frequency': '2100.00Mhz',
    'Min Frequency': '0.00Mhz',
    'Current Frequency': '2100.00Mhz',
    'CPU Usage Per Core': ['0.0%', '0.0%', '0.0%', '0.0%', '0.0%', '1.6%', '0.0%', '0.0%', '0.0%', '15.4%', '3.1%', '0.0%', '1.6%', '0.0%', '0.0%', '0.0%', '0.0%', '0.0%', '0.0%', '0.0%'],
    'Total CPU Usage': '1.6%'
}
```
