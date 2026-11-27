
# 32-Bit RISC-V Processor Design

## Project Overview

Designed and implemented a 32-bit RISC-V processor using Verilog HDL and Xilinx Vivado. The project focuses on processor architecture, digital logic design, instruction execution, and hardware verification through simulation.

The processor uses a single-cycle architecture, where each supported instruction is executed within one clock cycle.

## Architecture

- 32-bit processor datapath
- Single-cycle CPU architecture
- 32 general-purpose registers
- Arithmetic Logic Unit (ALU)
- Control Unit and instruction decoder
- Program Counter (PC)
- Instruction Memory
- Data Memory
- Immediate Generator
- Branch Unit
- Jump and Jump Register support

## Hardware Description Language and Tools

| Category | Technology |
|---|---|
| HDL | Verilog |
| EDA Tool | Xilinx Vivado |
| Architecture | RISC-V, RV32I-inspired |
| Verification | Verilog Testbenches |
| Implementation | Vivado Synthesis and Implementation |

## Project Modules

| Module | Description |
|---|---|
| ALU | Arithmetic and logical operations |
| Register File | 32 × 32-bit registers |
| Program Counter | Tracks instruction address |
| Instruction Memory | Stores program instructions |
| Data Memory | Supports load and store operations |
| Immediate Generator | Generates instruction immediates |
| Main Decoder | Generates control signals |
| ALU Decoder | Selects ALU operations |
| Branch Unit | Evaluates branch conditions |
| CPU Top Module | Integrates the processor components |

## Supported Operations Tested

- Arithmetic: ADD, SUB, ADDI
- Logical: AND, OR, XOR
- Shift: SLL, SRL, SRA
- Comparison: SLT, SLTU
- Memory: LW, SW
- Branch: BEQ
- Jump: JAL, JALR
- Immediate: LUI

*Note: This is an educational implementation of a subset of RV32I. The listed operations should not be interpreted as complete RV32I compliance.*

## Verification Results

The processor was tested using Verilog testbenches.

Verified results include:

- Register write and read operations
- Arithmetic instruction execution
- Load and store operations
- BEQ branch execution
- JAL and JALR jump execution
- Return address verification
- Incorrect-path instruction checks

## FPGA Synthesis and Implementation

The design successfully completed Vivado synthesis and implementation.

### Resource Utilization

| Resource | Utilization |
|---|---:|
| LUT | 1% |
| Flip-Flops | 1% |
| I/O | 47% |

### Timing Analysis

| Parameter | Result |
|---|---:|
| WNS | +0.268 ns |
| TNS | 0.000 ns |
| Clock Constraint | 10 ns (100 MHz) |

*Timing figures are from the current Vivado implementation report. No physical FPGA board testing has been performed.*

## Project Structure

```text
RISC_V_32BIT_CPU/
├── Reports/
│   ├── Utilization_Report.rpt
│   └── Post_Implementation_Timing_Summary.rpt
├── alu.v
├── register_file.v
├── program_counter.v
├── instruction_memory.v
├── imm_gen.v
├── main_decoder.v
├── alu_decoder.v
├── data_memory.v
├── branch_unit.v
├── riscv_cpu_top.v
├── tb_riscv_cpu_top.v
├── tb_riscv_branch.v
├── tb_riscv_jump.v
└── README.md
```

## Future Improvements

- Extend RV32I instruction support
- Add pipeline architecture
- Improve instruction and data memory design
- Expand verification coverage
- Perform FPGA board-level testing

## Author

**Somnath Suraj**

Electronics and Communication Engineering  
GitHub: https://github.com/SomnathSuraj007
