# Trace simulator

The [trace engine](../src/trace_simulator.py) tracks register dependencies, stage availability and operation latencies cycle by cycle. Memory operations use the [virtual memory model](../src/virtual_memory.py) and [cache hierarchy](../src/cache.py).

## Replay a sample

Start Python in the repository root. This example uses temporary files to replay the first 1,000 instructions without modifying the workload or configuration.

```python
from pathlib import Path
from itertools import islice
from tempfile import TemporaryDirectory
import subprocess
import sys

config = Path("config/phase3_report_config.ini")

def replay(entries):
    with TemporaryDirectory() as folder:
        sample = Path(folder) / "sample.trace"
        settings = Path(folder) / "settings.ini"
        with Path("phase3_traces/trace01.trace").open() as workload:
            sample.write_text("".join(islice(workload, 1000)))
        settings.write_text(config.read_text().replace(
            "dtlb_entries = 16", f"dtlb_entries = {entries}"
        ))
        subprocess.run([sys.executable, "-m", "src.main", "--trace", str(sample),
                        "--config", str(settings)], check=True)

replay(16)
```

Expect **1,000 instructions retired in 60,898 simulated cycles**. The report also shows instructions per cycle (IPC), stalls, address translation costs and L1 data cache activity.

For the full workload, run this command from the repository root.

```sh
python -m src.main --trace phase3_traces/trace01.trace --config config/phase3_report_config.ini
```

The [results log](../all_results.txt) contains reports for all ten [bundled traces](../phase3_traces/).

## Experiment — How many translations fit?

The sample accesses eight virtual pages. A data translation lookaside buffer (DTLB) caches recent virtual-to-physical page translations. What happens when it can hold only four entries?

In the same Python session, change only the DTLB capacity.

```python
replay(4)
```

| DTLB entries | Hits | Misses | Page faults | Translation penalty (cycles) | Total cycles | IPC |
|---:|---:|---:|---:|---:|---:|---:|
| 16 | 492 | 8 | 8 | 972 | 60,898 | 0.0164 |
| 4 | 0 | 500 | 8 | 5,400 | 65,326 | 0.0153 |

With 16 entries, all 492 accesses after the first eight hit in the DTLB. With four entries, every access required a page walk. The pages stayed resident in both runs, so the **4,428 extra cycles** came from repeated address translation while the page fault count stayed at eight.

## Trace format

Each line represents one operation. In this example, the addition needs the value loaded into `x5`, so the simulator must account for a read-after-write dependency.

```text
L 0x10000000 x5
ADD x6 x5 x4
MUL x8 x6 x5
S 0x10001000 x8
```

Loads and stores take a hexadecimal address followed by a destination or source register, respectively. Arithmetic operations take the destination first, then two sources.
