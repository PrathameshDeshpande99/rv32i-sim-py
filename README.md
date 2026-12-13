# RISC-V Processor Simulator

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Stdlib%20Only)-2ea44f?style=flat-square)
![ISA](https://img.shields.io/badge/ISA-RV32I%20Subset-0f766e?style=flat-square)
![Architecture](https://img.shields.io/badge/Pipeline-5--Stage%20In--Order-1e3a8a?style=flat-square)

**A cycle-accurate, five-stage pipelined RISC-V CPU simulator and cache/TLB trace engine built from scratch in pure Python.**

Every layer of the execution stack—from assembly tokenization and 32-bit machine-word encoding to inter-stage pipeline buffers, hazard stalling, branch squashing, and set-associative cache hierarchies—is implemented using only the Python standard library.

[Architecture](#architecture) · [Pipeline & Hazard Control](#pipeline--hazard-control) · [Memory & Cache Hierarchy](#memory--cache-hierarchy) · [Trace Simulator](#trace-driven-cache--tlb-simulator) · [Quickstart](#quickstart) · [Repository Map](#repository-map)

---

## Engineering Highlights

- **End-to-End Custom Toolchain:** Translates human-readable RISC-V assembly (`Convertor.py`) into 32-bit binary machine words (`Assembler.py`), loads them into byte-addressable big-endian memory (`instruction_loader.py`, `memory.py`), and executes them on a custom datapath (`cpu.py`).
- **Cycle-Accurate Reverse Clocking (`WB → IF`):** Evaluates pipeline stages in reverse order on every clock tick so downstream buffers drain before upstream instructions attempt to advance—faithfully modeling hardware backpressure without race conditions.
- **Explicit Data, Control & Structural Hazard Unit:** Detects Read-After-Write (RAW) dependencies across all three downstream pipeline registers (`RF/EX`, `EX/MEM`, `MEM/WB`), resolves branches in `RF` with sequential instruction squashing, and propagates multi-cycle memory stalls back to `IF`.
- **Configurable Cache & Virtual Memory Modeling:** Includes 2-way and 8-way set-associative caches with LRU and Random eviction policies (`processor_config.py`), paired with an `.ini`-configurable trace simulator (`trace_simulator.py`) for DTLB and cache latency sweeps.

---

## Architecture

### Stage-by-Stage Responsibilities

| Stage | Module | Microarchitectural Operations |
| --- | --- | --- |
| **IF** · Fetch | [`pipeline.py`](https://www.google.com/search?q=src/pipeline.py) | Translates instruction index to byte address (`PC × 4`), fetches the 32-bit instruction word, and tracks instruction memory access latency. |
| **RF** · Decode & Read | [`pipeline.py`](https://www.google.com/search?q=src/pipeline.py), [`registers.py`](https://www.google.com/search?q=src/registers.py) | Slices opcode, `funct3`/`funct7`, and register indices (`rs1`, `rs2`, `rd`); reads source operands; generates control signals (`doWB`); and resolves conditional branches. |
| **EX** · Execute | [`pipeline.py`](https://www.google.com/search?q=src/pipeline.py), [`alu.py`](https://www.google.com/search?q=src/alu.py) | Multiplexes register or sign-extended immediate operands, executes ALU arithmetic, calculates effective byte addresses, and initiates data memory requests. |
| **MEM** · Memory | [`pipeline.py`](https://www.google.com/search?q=src/pipeline.py), [`memory.py`](https://www.google.com/search?q=src/memory.py) | Completes loads/stores against big-endian RAM and selects either the loaded memory word or ALU output for write-back. |
| **WB** · Write-Back | [`pipeline.py`](https://www.google.com/search?q=src/pipeline.py), [`registers.py`](https://www.google.com/search?q=src/registers.py) | Commits the final result to destination register `rd` when `doWB` is asserted (preserving hardwired `x0 = 0`). |

### Supported RV32I Instruction Subset

The assembler ([`Assembler.py`](https://www.google.com/search?q=src/Assembler.py)) and decoder support an RV32I subset with custom branch and jump bit-packing:

| Category | Mnemonics | Format / Datapath Behavior |
| --- | --- | --- |
| **Arithmetic** | `add`, `sub`, `addi` | R-type register-register and I-type sign-extended immediate ALU operations (`ALU` → `rd`). |
| **Memory Access** | `lw`, `sw` | Base register + signed 12-bit offset → word-aligned byte address in big-endian memory. |
| **Conditional Branch** | `beq`, `bne`, `blt`, `bge` | Signed register comparison in `RF` → updates `PC` and flushes sequential fetch on taken branch. |
| **Unconditional Jump** | `jal` | Unconditional control transfer updating the program counter. |

---

## Pipeline & Hazard Control

Each cycle in [`Pipeline`](https://www.google.com/search?q=src/pipeline.py) performs three deterministic steps: (1) evaluates hazard conditions, (2) decrements remaining multi-cycle latency counters on active buffers, and (3) steps stages in reverse order (`WB → MEM → EX → RF → IF`).

### 1. Data Hazards (RAW Interlocks)

Before `RF` reads operands, the controller inspects pending destination registers (`rd`) across **`RF/EX`**, **`EX/MEM`**, and **`MEM/WB`**. If an incoming instruction's `rs1` or `rs2` matches any in-flight non-zero destination (`rd != x0`), the pipeline holds the dependent instruction in `IF/RF` while older instructions drain through `EX`, `MEM`, and `WB`.

### 2. Control Hazards (Branch Squashing)

In workloads like [`loop_test.asm`](https://www.google.com/search?q=assembly_programs/loop_test.asm) (`bne x1, x0, loop1`), the branch stalls in `RF` until `x1` resolves. Once the branch evaluates as taken, the controller squashes the speculatively fetched instruction sitting in `IF/RF` and redirects `PC`—synchronizing the redirect against whether `IF` completed its fetch cycle on that tick.

### 3. Structural Hazards (Backpressure Stalls)

A stage can complete its local computation while its downstream inter-stage buffer is still locked by a multi-cycle operation (such as a slow data memory access holding `EX/MEM`). Every stage checks **both local readiness and downstream buffer availability** before advancing, naturally propagating stalls upstream to `IF`.

---

## Memory & Cache Hierarchy

The architectural state consists of **32 × 32-bit general-purpose registers** ([`registers.py`](https://www.google.com/search?q=src/registers.py)) and a **byte-addressable big-endian main memory** ([`memory.py`](https://www.google.com/search?q=src/memory.py), defaulting to `4 KiB`). Cache geometry and replacement policies are parameterized in [`processor_config.py`](https://www.google.com/search?q=src/processor_config.py):

| Level | Capacity | Associativity | Replacement Policy | Hit Latency |
| --- | --- | --- | --- | --- |
| **L1 Instruction Cache** | 8 B | 2-way set-associative | LRU | 1 cycle |
| **L1 Data Cache** | 8 B | 2-way set-associative | LRU | 1 cycle |
| **L2 Unified Cache** | 32 B | 8-way set-associative | Random | 5 cycles |
| **Main Memory (RAM)** | 4 KiB | — | — | 20 cycles |

---

## Trace-Driven Cache & TLB Simulator

Alongside the assembly-driven CPU core, [`src/trace_simulator.py`](https://www.google.com/search?q=src/trace_simulator.py) implements a standalone trace-driven pipeline for evaluating memory hierarchy and virtual-address translation trade-offs across `.ini` hardware configurations.

* **Configurable DTLB & Cache Sweeps:** Parses `.ini` configuration files to benchmark translation lookaside buffer sizes, cache associativity, and miss penalties without assembly overhead.
* **Evaluated Across 10 Workloads:** Pre-computed simulation runs and DTLB comparison studies are documented in [`docs/trace-simulator.md`](https://www.google.com/search?q=docs/trace-simulator.md) and [`all_results.txt`](https://www.google.com/search?q=all_results.txt).

---

## Quickstart

No external dependencies or virtual environments are required—everything runs on Python 3's standard library.

### 1. Step Through a RAW Hazard Walkthrough

Consider [`assembly_programs/test_raw.asm`](https://www.google.com/search?q=assembly_programs/test_raw.asm), where `add x3, x1, x2` depends on the two preceding immediate loads:

| Assembly | Encoded Word | `x1` | `x2` | `x3` |
| --- | --- | --- | --- | --- |
| `addi x1, x0, 5` | `0x00500093` | `5` | `0` | `0` |
| `addi x2, x0, 3` | `0x00300113` | `5` | `3` | `0` |
| `add x3, x1, x2` | `0x002081b3` | `5` | `3` | **`8`** |

Run the snippet below from the [`src/`](https://www.google.com/search?q=src/) directory to assemble `test_raw.asm` and observe the machine words and architectural register state after each instruction commits:

```bash
cd src
python3 -c '
from instruction_loader import load_instructions
from pipeline import Pipeline
from registers import Registers
from alu import ALU
from utils import bit5

registers = Registers()
for word in load_instructions("test_raw")[:3]:
    pipe = Pipeline()
    pipe.IF_RF_Buffer["instruction"] = word
    pipe.rf_stage(registers)
    pipe.ex_stage(ALU())
    pipe.mem_stage()
    pipe.wb_stage(registers)
    print(f"{word.value:#010x}", [registers.read(bit5(i)).value for i in (1, 2, 3)])
'

```

**Expected Output:**

```text
0x00500093 [5, 0, 0]
0x00300113 [5, 3, 0]
0x002081b3 [5, 3, 8]

```

> Assembling a program also emits a full binary listing under [`debug/`](https://www.google.com/search?q=debug/test_raw_binary.txt) for bit-level inspection.

### 2. Explore Assembly Programs & Unit Tests

* **Unit Tests:** [`tests/test_sim.py`](https://www.google.com/search?q=tests/test_sim.py) — instruction-level and datapath verification.
* **Sample Workloads:** [`test_raw.asm`](https://www.google.com/search?q=assembly_programs/test_raw.asm) (RAW dependencies), [`loop_test.asm`](https://www.google.com/search?q=assembly_programs/loop_test.asm) (backward branch control hazards), and [`bubble_sort.txt`](https://www.google.com/search?q=assembly_programs/bubble_sort.txt) (memory + branching workload).

---

## Repository Map

```text
superscalar_processor_sim/
├── src/
│   ├── Convertor.py            # Assembly source parser & tokenizer
│   ├── Assembler.py            # RV32I bit-field encoder (R/I/S/B/J formats)
│   ├── instruction_loader.py   # Binary word loader & debug listing writer
│   ├── cpu.py                  # Top-level CPU state & memory layout wiring
│   ├── pipeline.py             # 5-stage pipeline buffers, hazard interlocks & branch flush
│   ├── alu.py                  # 32-bit arithmetic & comparison logic
│   ├── registers.py            # 32-register architectural file (x0–x31)
│   ├── memory.py               # Byte-addressable big-endian memory model
│   ├── processor_config.py     # L1i, L1d, L2 & RAM geometry/latency parameters
│   ├── trace_simulator.py      # Standalone .ini-driven cache & DTLB trace simulator
│   └── utils.py                # Fixed-width bit manipulation helpers
├── assembly_programs/          # RISC-V test programs (RAW, loops, bubble sort)
├── tests/                      # Simulator verification suite
├── docs/                       # Trace simulator guide & design notes
├── debug/                      # Generated binary machine-code listings
└── all_results.txt             # Benchmark outputs across 10 execution traces

```

---

## Authors

Built by **[Sarang Mittal](https://github.com/sm2909)** and **[Prathamesh Vijay Deshpande](https://github.com/PrathameshDeshpande99)** for Computer Organization and Architecture.