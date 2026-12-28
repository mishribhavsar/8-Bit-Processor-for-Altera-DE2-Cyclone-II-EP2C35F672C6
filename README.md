# 8-Bit RISC Processor

An 8-bit RISC processor in Verilog HDL for the Altera DE2 board (Cyclone II EP2C35F672C6). It has a 16-bit instruction encoding with 25 instructions and 5 flags. The same instruction set is built in three ways and all three cores run side by side on the board wrapper.

| Core | File |
|---|---|
| Single cycle | `rtl/processor.v` |
| 3 stage pipeline with forwarding | `rtl/processor_pipe.v` |
| Out-of-order with Tomasulo and a reorder buffer | `rtl/processor_ooo.v` |

This is the first version of the project. The [second version](https://github.com/mishribhavsar/8-Bit-Processor-for-Altera-DE2-Cyclone-II-EP2C35F672C6-v2) has a faster out-of-order core.

## Results

The out-of-order core takes 1.40x fewer cycles than the pipeline on three loop benchmarks with N = 100. This is the geometric mean.

| Benchmark | Instructions | Pipeline CPI | Out-of-order CPI | Speedup | Out-of-order CPI without FLAGS renaming |
|---|---|---|---|---|---|
| `alu_loop` | 507 | 1.39 | 1.21 | 1.14x | 2.00 |
| `mul_loop` | 598 | 2.82 | 1.68 | 1.67x | 3.16 |
| `muldiv_mix` | 895 | 3.21 | 2.23 | 1.43x | 3.22 |

Simulation of `mul_loop` in GTKWave with both cores running the same program. The pipeline finishes in 1687 cycles and the out-of-order core finishes in 1007.

![mul_loop on both cores](docs/images/mul_loop_pipeline_vs_ooo.png)

Every ALU instruction writes the flags. If FLAGS is not renamed each branch has to wait for the compare to commit and the out-of-order core becomes slower than the pipeline on all three benchmarks.

`mul_loop` takes about 10 cycles per iteration on the out-of-order core and about 17 on the pipeline. The limit here is the single MUL/DIV unit which takes 9 cycles. Both cores use the same unit.

## Out-of-order core

- 8 entry reorder buffer with 3 reservation stations and one common data bus
- R0 to R3 and FLAGS are renamed
- Backward branches are predicted taken and forward branches are predicted not taken
- A wrong branch is corrected when it commits
- Stores write memory at commit and a load waits for all older stores

[docs/ooo_design.md](docs/ooo_design.md) has a cycle by cycle trace. The waveform below is `mul_loop` in GTKWave. The MUL keeps its unit busy for 9 cycles while INC, CMP and BNE finish.

![mul_loop in GTKWave](docs/images/mul_loop_waveform.png)

## Pipeline

| Case | Handling | Cost |
|---|---|---|
| RAW hazard | Bypass from EX to ID | 0 |
| JMP | Resolved in ID | 1 bubble |
| BEQ or BNE taken | Resolved in EX | 2 bubbles |
| MUL or DIV | Pipeline stalls | 8 cycles |

### Layout on Sky130

The pipeline was taken from Verilog to GDSII with the open source Sky130 PDK. It meets timing with a 15 ns clock (66.7 MHz) and the layout is 454.5 µm × 454.5 µm. DRC has 0 violations and LVS matches. This is only the core without pads and it has not been fabricated.

![Layout of the pipeline in KLayout](docs/images/pipeline_layout.png)

This is the simulation of the final gates in GTKWave. The program adds the numbers from 1 to 10. R0 holds the running sum and `io_out` shows 55 when the core halts. `flush` goes high each time the branch is taken.

![Simulation of the final gates](docs/images/pipeline_waveform.png)

The scripts and reports are in the [second version](https://github.com/mishribhavsar/8-Bit-Processor-for-Altera-DE2-Cyclone-II-EP2C35F672C6-v2/tree/main/asic). The logic of the pipeline is the same in both.

## Instruction set

```
R-type   [15:11] opcode | [10:9] Rd | [8:7] Rs | [6:0] 0
I-type   [15:11] opcode | [10:9] Rd | [8]   0  | [7:0] imm8
```

| Opcode | Instruction | Operation | Flags |
|---|---|---|---|
| 00 | `ADD Rd, Rs` | Rd ← Rd + Rs | Z P C O A |
| 01 | `SUB Rd, Rs` | Rd ← Rd − Rs | Z P C(borrow) O A |
| 02 to 04 | `AND` / `OR` / `XOR Rd, Rs` | bitwise | Z P, C=O=A=0 |
| 05 | `NOT Rd` | Rd ← ~Rd | Z P, C=O=A=0 |
| 06 | `CMP Rd, Rs` | flags ← Rd − Rs | Z P C O A |
| 07 / 08 | `LSL` / `LSR Rd` | shift by 1 | Z P C O |
| 09 / 0A | `ROR` / `ROL Rd` | rotate by 1 | Z P C |
| 0B / 0C | `INC` / `DEC Rd` | ± 1 | Z P C O A |
| 0D | `MUL Rd, Rs` | Rd ← low byte of Rd × Rs | Z P, C=O=(high byte ≠ 0) |
| 0E | `DIV Rd, Rs` | Rd ← Rd / Rs | Z P, O=1 on ÷0 (Rd ← 0) |
| 0F | `NOP` | none | none |
| 10 | `LDI Rd, imm` | Rd ← imm | none |
| 11 / 12 | `LD` / `ST Rd, [addr]` | Rd ↔ M[addr] | none |
| 13 / 14 | `LDR` / `STR Rd, [Rs]` | Rd ↔ M[Rs] | none |
| 15 | `JMP addr` | PC ← addr | none |
| 16 / 17 | `BEQ` / `BNE addr` | branch on ZF | none |
| 18 | `HLT` | stop until reset | none |

Addresses 00 to FD are RAM. FE is the output port and FF is the input port.

## Verification

Run `./sim/run_iverilog.sh` with Icarus Verilog. For ModelSim use `do run_modelsim.do` from the `sim` folder.

| Testbench | What it checks |
|---|---|
| `tb_alu` | All 1,048,576 input combinations of the ALU |
| `tb_muldiv` | All 131,072 MUL and DIV operations with latency |
| `tb_cpu` | Each core against a reference model on 300 random programs |
| `tb_bench` | The three benchmarks on all cores |
| `tb_de2_top` | The board wrapper |

## Running on the DE2 board

1. Open `quartus/processor.qpf` in Quartus II 13.0 SP1 and compile it.
2. Set the RUN/PROG switch to RUN and program the board in JTAG mode with `output_files/processor.sof`.
3. Set SW[7:0] to 10 and press KEY[0] to reset. Then set SW[17] to 1.
4. All three cores should stop with LEDR showing 0x37 which is 55.

| Control | Function |
|---|---|
| KEY[0] | Reset |
| KEY[1] | One clock step |
| SW[17] | 0 for step mode and 1 for run mode |
| SW[16:15] | Core shown on the display |
| SW[14:13] | Register shown on HEX1 and HEX0 |
| SW[7:0] | Input port |

| Display | Shows |
|---|---|
| HEX7 and HEX6 | PC |
| HEX5 to HEX2 | Instruction |
| LEDR[7:0] | Output port |
| LEDR[17] | HLT |
| LEDG[4:0] | Flags |
