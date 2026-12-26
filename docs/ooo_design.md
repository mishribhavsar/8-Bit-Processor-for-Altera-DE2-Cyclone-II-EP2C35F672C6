# Out-of-Order Core Design Notes

These notes are for `rtl/processor_ooo.v`. The trace at the end comes from `tb/tb_trace_ooo.v` and can be run again.

## Why out-of-order

MUL and DIV take 9 cycles. In the pipeline everything behind a MUL has to wait even if it does not use the result. The out-of-order core lets the independent instructions run in that time and still updates registers and memory in program order.

## Main blocks

| Block | Size | Use |
|---|---|---|
| Rename table (RAT) | R0 to R3 and FLAGS | Points to the ROB entry with the latest value |
| Reorder buffer (ROB) | 8 entries | Keeps instructions in program order until commit |
| ALU reservation station | 4 entries | ALU operations and branches |
| MUL/DIV reservation station | 2 entries | MUL and DIV |
| Load/store reservation station | 4 entries | LD, LDR, ST and STR |
| Common data bus (CDB) | 1 result per cycle | Sends the result and its tag to the ROB and reservation stations |

## Path of an instruction

1. Dispatch gives the instruction a ROB entry and renames its destination register and FLAGS to that entry. A source comes from the register file or the ROB or the CDB. If it is not ready the reservation station stores the tag and waits.
2. Each reservation station issues its oldest ready entry.
3. The ALU takes 1 cycle and MUL/DIV takes 9 cycles.
4. The result goes on the CDB and wakes up the entries waiting for that tag. If two results are ready the older one goes first.
5. Commit happens in order. Registers, flags and memory change only at this point.

## FLAGS renaming

Every ALU instruction in this ISA writes all five flags. Without renaming a branch has to wait for every older ALU instruction. With FLAGS in the rename table each instruction makes its own copy of the flags and a branch waits only for the CMP it needs.

With `FLAG_RENAME = 0` the CPI goes from 1.21 to 2.00 on `alu_loop` and from 1.68 to 3.16 on `mul_loop` and from 2.23 to 3.22 on `muldiv_mix`. All three are slower than the pipeline.

## Branches

JMP is resolved at dispatch and costs 1 bubble. Backward branches are predicted taken and forward branches are predicted not taken. If the prediction was wrong everything younger is flushed when the branch reaches the head of the ROB. Nothing younger has written a register or memory by then.

## Loads and stores

Stores write memory only at commit. A load is issued only when there is no older store in the ROB. This is slower but no address compare is needed.

## Trace of `mul_loop` with N = 4

```
03 loop: LDI R2, 7
04       MUL R2, R1
05       ADD R0, R2
06       INC R1
07       CMP R1, R3
08       BNE loop
```

In the trace `t` is the ROB tag.

```
cyc | dispatch (pc:instr ->tag) | issue          | CDB    | commit     | ROB entries
  4 | 03:8407 ->t3              |                |        | t0 pc 00   | 3     LDI R2,7   (ready at dispatch)
  5 | 04:6c80 ->t4              |                |        | t1 pc 01   | 3     MUL R2,R1
  6 | 05:0100 ->t5              | MD:t4          |        | t2 pc 02   | 3     MUL starts (9 cycles)
  7 | 06:5a00 ->t6              |                |        | t3 pc 03   | 3     INC R1
  8 | 07:3380 ->t7              | ALU:t6         |        |            | 3     INC runs while MUL busy
  9 | 08:b803 ->t0 redir        |                | t6=02  |            | 4     BNE predicted taken -> fetch loop
 10 | -                         | ALU:t7         |        |            | 5     CMP runs (got R1 from INC via CDB)
 11 | 03:8407 ->t1              |                | t7=fe  |            | 5     next LDI and CMP flags on CDB
 12 | 04:6c80 ->t2              | ALU:t0         |        |            | 6     next MUL dispatched and BNE resolved
 13 | 05:0100 ->t3              |                | t0=00  |            | 7     next ADD dispatched
 14 | (stall: ROB full)         |                |        |            | 8
 15 | (stall)                   |                | t4=07  |            | 8     MUL result 7*1 on CDB
 16 | (stall)                   | ALU:t5  MD:t2  |        | t4 pc 04   | 8     ADD runs and next MUL starts
```

- INC, CMP and BNE of the first iteration run while the MUL is still busy.
- BNE gets the flags of CMP in cycle 12 without waiting for CMP to commit.
- The second MUL is dispatched in cycle 12 while the first one still owns the old R2.
- The second MUL starts in cycle 16 as soon as the unit is free.

## Limitations

- Only one result per cycle on the CDB
- One instruction dispatched and committed per cycle
- A wrong branch waits until commit before it is corrected
- Loads wait for all older stores
- MUL/DIV is not pipelined
