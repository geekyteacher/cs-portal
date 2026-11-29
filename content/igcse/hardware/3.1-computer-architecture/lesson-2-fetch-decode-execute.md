---
title: "Lesson 2: Fetch-decode-execute cycle"
description: Explain the fetch, decode, and execute stages and trace how registers and buses change.
type: lesson
order: 2
draft: false
---

## Learning goals

- Describe each stage of the fetch-decode-execute (FDE) cycle.
- Explain how the PC, MAR, MDR, CIR, ACC, ALU, CU, and buses are used.
- Trace a short sequence of instructions in register and memory tables.

## 1. The FDE cycle

### Fetch

1. The PC holds the address of the next instruction.
2. The address in the PC is copied into the MAR.
3. The address travels from the CPU to RAM on the address bus.
4. The CU sends a read signal on the control bus.
5. The instruction at that address travels on the data bus into the MDR.
6. The instruction is copied from the MDR into the CIR.
7. The PC increments to point to the next instruction.

### Decode

1. The CU examines the instruction in the CIR.
2. The CU uses the CPU's instruction set to interpret the instruction.
3. The instruction is split into an **opcode** (what to do) and an
   **operand** (the data or memory address used).
4. The CU prepares the required control signals.

### Execute

1. The CU sends control signals to carry out the instruction.
2. A memory operand may be addressed using the MAR and fetched into the MDR.
3. Arithmetic or logic operations are performed by the ALU.
4. The result can be stored in the ACC.
5. The cycle repeats.

> [!NOTE]
>
> The PC usually increments during the fetch stage. If an instruction is a
> branch or jump, a later instruction may alter the PC instead.

## 2. Worked trace

| Address | Contents |
| ---: | --- |
| 00 | `LDA 04` |
| 01 | `SUB 05` |
| 02 | `STA 06` |
| 03 | `HLT` |
| 04 | `5` |
| 05 | `2` |
| 06 | `0` |

| Cycle | Instruction | Register changes | Execution |
| --- | --- | --- | --- |
| 1 | `LDA 04` | `PC=00`; `MAR=00`; `MDR=LDA 04`; `CIR=LDA 04`; then `PC=01` | Load value 5 from address 04 into ACC. `ACC=5`. |
| 2 | `SUB 05` | `PC=01`; `MAR=01`; `MDR=SUB 05`; `CIR=SUB 05`; then `PC=02` | Fetch value 2 from address 05; ALU calculates `5 - 2`. `ACC=3`. |
| 3 | `STA 06` | `PC=02`; `MAR=02`; `MDR=STA 06`; `CIR=STA 06`; then `PC=03` | Store ACC value 3 at address 06. |
| 4 | `HLT` | `PC=03`; `MAR=03`; `MDR=HLT`; `CIR=HLT`; then `PC=04` | The instruction stops the program. |

At the end, address 06 contains 3.

## Practice

### A. Put the stages in order

Write 1 to 6:

- The instruction is copied from the MDR into the CIR.
- The PC holds the address of the next instruction, which is copied into the MAR.
- The CU decodes the instruction in the CIR and sends control signals.
- The address in the MAR is sent along the address bus.
- The PC increments to the next instruction address.
- The instruction is sent along the data bus into the MDR.

### B. Trace the instruction

Using the RAM table above, complete the trace for `SUB 05`.

| Register | Before instruction | After instruction |
| --- | --- | --- |
| PC | 01 | |
| MAR | | |
| MDR | | |
| CIR | | |
| ACC | 5 | |

### C. Exam-style question

Describe how the CPU executes the instruction `ADD 04` when RAM address 04
contains 7. Include the PC, MAR, MDR, CIR, ACC, ALU, and buses.

## Exit check

1. What happens during fetch?
2. What is the difference between opcode and operand?
3. Why is the MDR copied to the CIR?
4. When is the ALU used in this cycle?
5. What happens to the PC after an instruction has been fetched?

## Answers

<details>
<summary>Show answer guidance</summary>

**A.**

1. The PC holds the address of the next instruction, which is copied into the MAR.
2. The address in the MAR is sent along the address bus.
3. The instruction is sent along the data bus into the MDR.
4. The instruction is copied from the MDR into the CIR.
5. The CU decodes the instruction and sends control signals.
6. The PC increments to the next instruction address.

**B.** After fetch and execution: PC = 02, MAR = 01, MDR = `SUB 05`,
CIR = `SUB 05`, and ACC = 3.

</details>
