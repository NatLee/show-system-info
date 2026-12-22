[Back to the README](../README.md)

# Command line and JSON

Everything marked *1.1* needs ShowSys 1.1.0 or newer (`pip install -U showsys`).

## Command-line options

Pick one section. Without one, `showsys` prints the summary.

| Option | Shows |
|---|---|
| *(none)* | Summary: system, memory and swap |
| `-d`, `--details` | System, boot time, CPU, memory, swap and network |
| `-b`, `--boot_time` | Boot time |
| `-m`, `--memory` | Memory |
| `-s`, `--swap` | Swap |
| `-c`, `--cpu` | Cores, frequencies, and usage per core measured over one second |
| `-n`, `--network` | Network interfaces with their IPv4 and MAC addresses, and total traffic |
| `-a`, `--all` *1.1* | `--details` plus disks, sensors, top processes and GPUs |
| `--disk` *1.1* | Partitions with their usage, and bytes read and written since boot |
| `--sensors` *1.1* | Temperatures, fans and battery |
| `--top [N]` *1.1* | The N busiest processes (default 5), measured over one second |
| `--gpu` *1.1* | NVIDIA GPUs: memory, utilization, temperature, power (needs `showsys[gpu]`) |

If you pass several sections, the first one in this table wins, as it always has.

| Option | Does |
|---|---|
| `-j`, `--json` *1.1* | Print JSON instead of text. Works with every section and with `--watch` |
| `--sort {cpu,memory}` *1.1* | Order the processes of `--top` and `--all` (default `cpu`) |
| `-w`, `--watch [SECONDS]` *1.1* | Print a line of live readings every SECONDS (default 1) until Ctrl+C |
| `--count N` *1.1* | Stop `--watch` after N readings |
| `-V`, `--version` *1.1* | Print the version |
| `-h`, `--help` | List the options |

`python -m showsys` works like the `showsys` command, which helps when the scripts folder is not on `PATH`.

### Exit status

| Status | Meaning |
|---|---|
| `0` | It worked, including when you stop `--watch` with Ctrl+C |
| `1` | Something failed. The error report is printed (on stderr with `--json`) |
| `2` | The options were wrong (for example `--top 0`) |

Up to 1.1.0, `showsys` exited with `0` even when it failed.

### Live mode

`--watch` prints one line per reading. Each line covers the time since the previous one, so the rates
are per second over that window:

```text
$ showsys --watch 1 --count 5
TIME         CPU     MEM    SWAP  NET SENT/s  NET RECV/s  DISK READ/s  DISK WRITE/s
20:59:57   12.8%    7.8%    0.6%      1.12MB     36.24MB        0.00B      204.54MB
20:59:58   12.4%    7.8%    0.6%      1.06MB     35.93MB        0.00B        2.84GB
20:59:59    9.2%    7.8%    0.6%      1.27MB     33.57MB        0.00B         0.00B
21:00:00    9.0%    7.8%    0.6%      1.33MB     33.33MB        0.00B         0.00B
21:00:01    7.7%    7.8%    0.6%      1.31MB     32.52MB        0.00B         0.00B
```

With `--json` you get one JSON object per line ([JSON Lines](https://jsonlines.org/)), ready to append
to a log file:

```bash
showsys --watch 1 --json >> metrics.jsonl
```

```json
{"timestamp": "2026-11-03T21:00:02+08:00", "interval_seconds": 1.0, "cpu_percent": 9.3, "memory_percent": 7.8, "swap_percent": 0.6, "net_sent_per_sec": 1272933.6, "net_recv_per_sec": 36152602.1, "disk_read_per_sec": 0.0, "disk_write_per_sec": 0.0}
```

## JSON output

`--json` prints the same sections as the text, with plain numbers instead of formatted strings:

```text
$ showsys --memory --json
{
  "timestamp": "2026-11-03T20:59:53+08:00",
  "memory": {
    "total": 32400801792,
    "available": 29939556352,
    "used": 2461245440,
    "free": 13936041984,
    "percent": 7.6
  }
}
```

- Sizes are bytes, frequencies MHz, temperatures degrees Celsius, percentages 0 to 100.
- A value the OS doesn't report is `null`. In `sensors`, an empty list means "supported here, but none found".
- `timestamp` is the local time when the collection started.
- The sections are `system`, `boot`, `cpu`, `memory`, `swap`, `network`, `disk`, `sensors`,
  `processes` and `gpu`. `showsys --all --json` has all of them.
- If something goes wrong, the error goes to stderr, so stdout never holds half a document, and the exit status is `1`.

For example, the memory use in a shell script:

```bash
showsys -m --json | python -c "import json, sys; print(json.load(sys.stdin)['memory']['percent'])"
```
