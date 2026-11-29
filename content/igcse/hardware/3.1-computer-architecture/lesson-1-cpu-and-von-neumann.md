---
title: "Lesson 1: CPU and Von Neumann architecture"
description: Learn the CPU's role, microprocessors, ALU, CU, registers, buses, and the stored-program concept.
type: lesson
order: 1
draft: false
---

## Learning goals

- Describe the purpose of the CPU and a microprocessor.
- Explain the stored-program concept.
- Describe the roles of the ALU and control unit.
- Identify and describe the five specialised registers and three system buses.

## 1. The CPU and microprocessor

The **central processing unit (CPU)** processes instructions and data that
are input into a computer so that useful results can be output. It executes
program instructions stored in main memory (RAM) and coordinates the
hardware and movement of data around the computer.

A **microprocessor** is a type of integrated circuit contained on a single
chip. It contains the processor's core logic circuits, which may include
millions or billions of microscopic transistors. Microprocessors are used in
general-purpose systems and in dedicated embedded devices.

> [!TIP]
>
> In an exam, write "The CPU processes instructions and data to produce an
> output." Do not rely on vague descriptions such as "it is the brain."

### Starter: calculator input-process-output

| Stage | Example |
| --- | --- |
| **Input** | The user presses the `+` key or digit buttons. |
| **Process** | The CPU fetches and executes the program instructions; the ALU performs the calculation. |
| **Output** | The result is displayed on the screen. |

## 2. Von Neumann architecture

Before stored-program machines, changing a task could require fixed wiring or
physical rewiring. John von Neumann proposed that program instructions and
data should be stored together in the same main memory using binary values.

This is the **stored-program concept**. A single processor repeatedly fetches,
decodes, and executes instructions sequentially. The same hardware can run
different software simply by loading another program into RAM.

## 3. Processing units

| Component | Primary role |
| --- | --- |
| **Control Unit (CU)** | Coordinates the CPU and fetch-decode-execute cycle. It decodes instructions and sends control signals to the ALU, memory, and input/output devices. |
| **Arithmetic Logic Unit (ALU)** | Performs arithmetic operations, such as addition and subtraction, and logic operations, such as comparisons and Boolean AND, OR, and NOT. |

## 4. Specialised CPU registers

Registers are small, very fast storage locations inside the CPU.

| Register | Full name | Role |
| --- | --- | --- |
| **PC** | Program Counter | Holds the memory address of the next instruction to be fetched. |
| **MAR** | Memory Address Register | Holds the address in RAM that is currently being read from or written to. |
| **MDR** | Memory Data Register | Holds data or an instruction fetched from RAM, or data waiting to be written to RAM. |
| **CIR** | Current Instruction Register | Holds the instruction currently being decoded and executed. |
| **ACC** | Accumulator | Temporarily holds data and intermediate results during ALU calculations. |

The **MAR holds an address**; the **MDR holds data or an instruction**.

## 5. System buses

| Bus | Direction | Information carried |
| --- | --- | --- |
| **Address bus** | Unidirectional: CPU to RAM or other memory | Memory addresses copied from the MAR. |
| **Data bus** | Bidirectional | Data and instructions between RAM and CPU. |
| **Control bus** | Bidirectional | Control signals such as Read, Write, and clock signals. |

## Practice

1. Define **microprocessor** and explain the role of the CPU.
2. Describe the stored-program concept.
3. Give one difference between the MAR and MDR.
4. A CPU reads an instruction from RAM. Which bus carries the address,
   which bus carries the instruction, and which unit sends control signals?

| Component | One exact role |
| --- | --- |
| ALU | |
| CU | |
| PC | |
| MAR | |
| MDR | |
| CIR | |
| ACC | |

## Exit check

1. What is stored together in Von Neumann memory?
2. Why can a Von Neumann computer run different programs?
3. What is the role of the ALU?
4. Which register holds the address of the next instruction?
5. Why is the data bus bidirectional?

## Answers

<details>
<summary>Show answer guidance</summary>

1. A microprocessor is an integrated circuit on a single chip containing the
   CPU's core logic. The CPU processes instructions and data to produce an
   output.
2. Program instructions and data are stored together in main memory in binary
   and are fetched and executed sequentially.
3. The MAR holds an address; the MDR holds the data or instruction associated
   with an address.
4. The address bus carries the address, the data bus carries the instruction,
   and the control unit sends control signals on the control bus.

</details>
