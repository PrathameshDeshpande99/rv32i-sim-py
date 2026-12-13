# RISC-V Assembly and Pipeline Simulation

Two independent Python tools for studying computer architecture. The **assembly parser and CPU model** show how RISC-V instructions are encoded and move through a pipeline. The **trace simulator** measures timing and memory behavior from recorded operations. It reads traces directly and runs its own pipeline.

| Start here | Input | What to inspect |
|---|---|---|
| [Assembly parser and CPU model](#assembly-parser-and-cpu-model) | [Assembly programs](assembly_programs/) | Machine words, register dependencies and pipeline stages |
| [Trace simulator](#trace-simulator) | [Workload traces](phase3_traces/) and [configuration](config/phase3_report_config.ini) | Cycles, stalls, IPC, cache activity and page faults |

Run the examples from the repository root. Both use the Python standard library and were tested with Python 3.14 on macOS.

## Assembly parser and CPU model

The [parser](src/Convertor.py) converts assembly into structured instructions. The [assembler](src/Assembler.py) encodes them as 32-bit words. The [CPU model](src/cpu.py) defines a five-stage pipeline for an RV32I-style instruction set.

```mermaid
flowchart LR
    IF[Fetch] --> RF[Decode / register read] --> EX[Execute] --> MEM[Memory] --> WB[Write back]
```

### Assemble a register dependency

In [test_raw.asm](assembly_programs/test_raw.asm), the final addition reads both registers written by the preceding instructions. This is a read-after-write hazard if either result is still in the pipeline.

| Assembly | Encoded word | Operation |
|---|---|---|
| `addi x1, x0, 5` | `0x00500093` | Set x1 to 5 |
| `addi x2, x0, 3` | `0x00300113` | Set x2 to 3 |
| `add x3, x1, x2` | `0x002081b3` | Add x1 and x2 into x3 |

```sh
PYTHONPATH=src python3 -c 'from instruction_loader import load_instructions; print([hex(i.value) for i in load_instructions("test_raw")[:3]])'
```

The [loader](src/instruction_loader.py) writes a binary listing to `debug/test_raw_binary.txt` and appends four no-ops by default. The command prints the first three words without leading zeros. An import-time conversion in the parser may report a missing input file before the requested program assembles.

**Execution status.** Assembly works independently. Full CPU execution currently stops during initialization because the CPU and cache constructor signatures differ. The [pipeline implementation](src/pipeline.py) and [instruction tests](tests/test_sim.py) describe the intended execution behavior.

## Trace simulator

The [trace engine](src/trace_simulator.py) tracks register dependencies, stage availability and operation latencies cycle by cycle. Memory operations use the [virtual memory model](src/virtual_memory.py) and [cache hierarchy](src/cache.py).

### Replay a sample

Run the first 1,000 instructions of a bundled workload.

```sh
sample=$(mktemp)
head -n 1000 phase3_traces/trace01.trace > "$sample"
python3 -m src.main --trace "$sample" --config config/phase3_report_config.ini
```

Expect **1,000 instructions retired in 60,898 simulated cycles**. The report also shows instructions per cycle (IPC), stalls, address translation costs and L1 data cache activity.

To replay the complete workload, replace `"$sample"` with `phase3_traces/trace01.trace`. The [results log](all_results.txt) contains reports for all ten [bundled traces](phase3_traces/).

### Experiment — How many translations fit?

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

[Prathamesh Vijay Deshpande](https://github.com/PrathameshDeshpande99) and [Sarang Mittal](https://github.com/sm2909) built these tools for their Computer Organization and Architecture course.

[Development notes](docs/development-notes.md)
