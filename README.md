# RISC-V Processor Simulator

A Python simulator for studying how register dependencies, cache accesses and virtual memory affect a five-stage processor pipeline. The project includes an RV32I-style assembler and CPU model, plus a trace simulator for repeatable performance experiments.

[Run a trace](#quick-start) · [Compare TLB sizes](#experiment-how-many-translations-fit) · [Browse results](all_results.txt) · [Explore the source](#architecture)

## Quick start

From the repository root, run the first 1,000 instructions of a bundled workload. Trace replay uses the Python standard library. The commands below were tested with Python 3.14 on macOS.

```sh
sample=$(mktemp)
head -n 1000 phase3_traces/trace01.trace > "$sample"
python3 -m src.main --trace "$sample" --config config/phase3_report_config.ini
```

Expect **1,000 instructions retired in 60,898 simulated cycles**. The report also shows instructions per cycle (IPC), stalls, address translation costs and L1 data cache activity.

To replay the complete workload, replace `"$sample"` with `phase3_traces/trace01.trace`. The [results log](all_results.txt) contains reports for all ten [bundled traces](phase3_traces/).

## Experiment: How many translations fit?

The sample accesses eight virtual pages. A data translation lookaside buffer (DTLB) caches recent virtual-to-physical page translations. What happens when it can hold only four entries?

Run this in the same shell to repeat the sample with a temporary copy of the [configuration](config/phase3_report_config.ini).

```sh
small=$(mktemp)
sed 's/dtlb_entries = 16/dtlb_entries = 4/' config/phase3_report_config.ini > "$small"
python3 -m src.main --trace "$sample" --config "$small"
```

| DTLB entries | Hits | Misses | Page faults | Translation penalty (cycles) | Total cycles | IPC |
|---:|---:|---:|---:|---:|---:|---:|
| 16 | 492 | 8 | 8 | 972 | 60,898 | 0.0164 |
| 4 | 0 | 500 | 8 | 5,400 | 65,326 | 0.0153 |

With 16 entries, all 492 accesses after the first eight hit in the DTLB. With four entries, every access required a page walk. The pages stayed resident in both runs, so the **4,428 extra cycles** came from repeated address translation while the page fault count stayed at eight.

## Architecture

```mermaid
flowchart LR
    IF[Fetch] --> RF[Decode / register read] --> EX[Execute] --> MEM[Memory] --> WB[Write back]
    MEM --> VM[Address translation] --> L1[L1 data cache] --> RAM[Main memory]
```

| Component | What to explore |
|---|---|
| [Assembler](src/Assembler.py) and [CPU](src/cpu.py) | Follow assembly instructions into the processor model and inspect [instruction tests](tests/test_sim.py). |
| [Pipeline](src/pipeline.py) | Trace register operands and results through the buffers between stages. |
| [Trace simulator](src/trace_simulator.py) | See how pending register writes and busy stages stall later instructions. |
| [Virtual memory](src/virtual_memory.py) and [cache](src/cache.py) | Follow a memory access through translation, page replacement and cache lookup. |

The command-line entry point currently runs trace replay. The [assembly examples](assembly_programs/) use a separate instruction format. Passing a program name alone does not launch the CPU model.

### Trace format

Each line represents one operation. In this example, the addition needs the value loaded into `x5`, so the simulator must account for a read-after-write dependency.

```text
L 0x10000000 x5
ADD x6 x5 x4
MUL x8 x6 x5
S 0x10001000 x8
```

Loads and stores take a hexadecimal address followed by a destination or source register, respectively. Arithmetic operations take the destination first, then two sources.

## Authors

[Prathamesh Vijay Deshpande](https://github.com/PrathameshDeshpande99) and [Sarang Mittal](https://github.com/sm2909) built this simulator for their Computer Organization and Architecture course.

[Development notes](docs/development-notes.md)
