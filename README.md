# RISC-V Processor Simulator

## Overview

A **five-stage RISC-V CPU simulator built from scratch in pure Python**. The project follows an instruction from assembly source to a 32-bit machine word, through the pipeline, and into the register file or memory.

The central design question is **when can an instruction safely advance?** A register may still be waiting for a write, a memory access may occupy the next stage, or a taken branch may invalidate an instruction already fetched. The simulator models each of these decisions explicitly.

[CPU architecture](#cpu-architecture) · [Pipeline control](#pipeline-control) · [Quickstart](#quickstart) · [Independent trace simulator](docs/trace-simulator.md)

---

## Preview

```mermaid
flowchart LR
    IF["IF · Fetch"] -->|IF/RF| RF["RF · Decode & read"]
    RF -->|RF/EX| EX["EX · Execute"]
    EX -->|EX/MEM| MEM["MEM · Memory"]
    MEM -->|MEM/WB| WB["WB · Write back"]
    WB -. register update .-> R[(Register file)]
    R -. operands .-> RF
    RF -. taken branch .-> IF
    classDef stage fill:#153353,stroke:#5895c7,color:#fff
    classDef state fill:#115e59,stroke:#2dd4bf,color:#fff
    class IF,RF,EX,MEM,WB stage
    class R state
```

*The four interstage buffers hold work in progress. Register writes and branch decisions feed back into earlier stages.*

Consider the three instructions in [test_raw.asm](assembly_programs/test_raw.asm). Both inputs to the final addition come from earlier instructions.

| Assembly | Machine word | x1 | x2 | x3 |
|---|---|---:|---:|---:|
| `addi x1, x0, 5` | `0x00500093` | 5 | 0 | 0 |
| `addi x2, x0, 3` | `0x00300113` | 5 | 3 | 0 |
| `add x3, x1, x2` | `0x002081b3` | 5 | 3 | **8** |

*Register values after each write-back, measured by stepping through the stages one instruction at a time. [Reproduce the walkthrough](#quickstart).*

---

## CPU architecture

### 1. From assembly to instruction memory

The [parser](src/Convertor.py) reads assembly source, the [assembler](src/Assembler.py) encodes instruction fields, and the [loader](src/instruction_loader.py) returns fixed-width words. The [CPU](src/cpu.py) places successive words four bytes apart in byte-addressable memory.

The processor uses an **RV32I subset** with project-specific branch and jump encoding. The decoder covers the following operations.

| Group | Instructions | Datapath |
|---|---|---|
| Arithmetic | `add`, `sub`, `addi` | Register or immediate operand → ALU → register |
| Memory | `lw`, `sw` | Base register + signed offset → word address |
| Conditional branches | `beq`, `bne`, `blt`, `bge` | Register comparison → next fetch address |
| Jump | `jal` | Unconditional control transfer |

### 2. Inside the five stages

| Stage | What happens to an instruction |
|---|---|
| **IF** · Fetch | Convert the instruction index to a byte address with `PC × 4`. Fetch the word and record the access latency. |
| **RF** · Decode and register read | Extract the opcode, function fields and register indices. Read operands, generate control signals and evaluate branches. |
| **EX** · Execute | Select a register or signed immediate as the second ALU input. Compute an arithmetic result or effective address and initiate data access. |
| **MEM** · Memory | Select the loaded word or ALU result for write-back. A store carries its data separately and skips register write-back. |
| **WB** · Write-back | Update the destination register when the instruction's `doWB` flag is set. |

One detail matters for stores. In `sw x20, 4(x5)`, the ALU needs **x5 + 4** while memory needs **the value in x20**. The execute stage reconstructs the split offset from the instruction and preserves the store data in a separate buffer field.

### 3. Registers, memory and caches

The [register file](src/registers.py) contains 32 registers of 32 bits each. The [memory model](src/memory.py) stores words in big-endian byte order. The [processor configuration](src/processor_config.py) defines separate instruction and data caches backed by a shared L2.

| CPU configuration | Capacity | Associativity | Replacement | Latency |
|---|---:|---:|---|---:|
| L1 instruction | 8 B | 2-way | LRU | 1 cycle |
| L1 data | 8 B | 2-way | LRU | 1 cycle |
| L2 | 32 B | 8-way | Random | 5 cycles |
| Main memory | 4 KiB default | — | — | 20 cycles |

---

## Pipeline control

The [pipeline controller](src/pipeline.py) checks dependencies, updates each buffer's remaining cycles, then processes stages **from write-back toward fetch**. This ordering lets an older instruction free a buffer before a younger instruction tries to enter it in the same cycle.

### Data hazards

In the preview, `add x3, x1, x2` needs two results. Before register read, the controller compares the source fields with pending destinations in **RF/EX**, **EX/MEM** and **MEM/WB**. A matching write to a nonzero register holds the addition in IF/RF while older instructions continue. The addition can proceed only after both dependencies clear.

### Control hazards

The [loop example](assembly_programs/loop_test.asm) decrements x1 and branches back with `bne x1, x0, loop1`. The branch first needs the updated counter. Once the comparison resolves, a taken branch clears the sequential instruction in IF/RF and redirects the program counter. The redirect accounts for whether fetch advanced in that cycle.

### Structural hazards

A stage can finish its own work while the next buffer is still occupied. For example, a long memory access can hold EX/MEM, preventing the next ALU result from advancing. The controller checks **both readiness and destination availability** before moving an instruction. That delay can propagate back to fetch.

---

## Quickstart

The simulator uses the **Python standard library**. No third-party packages are required for these examples.

Start Python in the [src](src/) directory and run the following snippet. It assembles the preview program, supplies each word directly to the decode stage and shares one register file across all three instructions.

```python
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
```

The final three lines show the machine word followed by the values of x1, x2 and x3.

```text
0x00500093 [5, 0, 0]
0x00300113 [5, 3, 0]
0x002081b3 [5, 3, 8]
```

This walkthrough isolates the datapath. It bypasses instruction fetch, overlapping execution and cache timing. The loader also writes a [binary listing](debug/test_raw_binary.txt).

<details>
<summary>Current integration limitations</summary>

The parser attempts to convert `text_input.txt` at import time. If that file is absent, it prints a missing-file message before loading the requested program.

Full execution through `CPU()` currently stops at cache initialization. The cache interface expects a virtual memory argument and returns separate translation and cache latencies for data accesses. The CPU and pipeline still use the earlier interface.

</details>

---

## Independent trace simulator

The [trace simulator](src/trace_simulator.py) runs its own pipeline over recorded operations. It takes a trace and an INI file directly, bypassing the assembly parser and CPU model.

[Replay a workload and compare DTLB sizes](docs/trace-simulator.md) · [View reports for all ten traces](all_results.txt)

---

## Authors

[Prathamesh Vijay Deshpande](https://github.com/PrathameshDeshpande99) and [Sarang Mittal](https://github.com/sm2909) developed this project for their Computer Organization and Architecture course.

[Development notes](docs/development-notes.md) · [Instruction tests](tests/test_sim.py) · [Bubble sort example](assembly_programs/bubble_sort.txt)
