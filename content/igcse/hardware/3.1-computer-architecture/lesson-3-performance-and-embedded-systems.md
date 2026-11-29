---
title: "Lesson 3: Performance, instruction sets, and embedded systems"
description: Compare CPU performance factors, explain instruction sets, and distinguish embedded and general-purpose systems.
type: lesson
order: 3
draft: false
---

## Learning goals

- Explain how clock speed, cores, and cache affect CPU performance.
- Define an instruction set and machine code.
- Compare embedded systems with general-purpose computers.
- Identify common examples of embedded systems.

## 1. CPU performance

### Clock speed

**Clock speed** is the number of clock pulses generated per second. It is
measured in hertz (Hz); 1 GHz is one billion cycles per second.

A higher clock speed allows more cycles per second and can allow more
instructions to be processed. It also normally produces more heat and uses
more power.

### Number of cores

Each **core** is an independent processing unit containing its own ALU, CU,
and registers. More cores can allow tasks or software threads to run at the
same time.

Software must be written or configured to use multiple threads. One
single-threaded program may not use every core effectively.

### Cache size

**Cache** is very fast memory built into or close to the CPU. It stores
frequently used instructions and data so the CPU does not have to wait as
often for slower main RAM.

| Cache level | Typical feature |
| --- | --- |
| **L1** | Fastest, smallest, and closest to a core |
| **L2** | Larger and slightly slower than L1 |
| **L3** | Largest and shared between cores or further from a core |

## 2. Instruction sets

An **instruction set** is a list of all the commands that a CPU can process.
The commands are in **machine code**, represented using binary values.

Examples include load (`LDA`), store (`STA`), add (`ADD`), subtract (`SUB`),
branch (`BRA`), and halt (`HLT`) instructions.

The control unit decodes an instruction using the CPU's instruction set.

## 3. Embedded systems

An **embedded system** is built into a larger device to perform one dedicated
function or a small set of dedicated functions. It often runs firmware stored
in ROM or flash memory and is not normally reprogrammed by an ordinary user.

Common syllabus examples include:

- Domestic appliances such as washing machines
- Cars, including ABS and engine control units
- Security alarms
- Lighting systems
- Vending machines

### General-purpose computers

A **general-purpose computer** can perform many functions because the user
can install and run different applications. Examples include PCs, laptops,
tablets, and smartphones.

| Feature | Embedded system | General-purpose computer |
| --- | --- | --- |
| Software purpose | One dedicated function or a few functions | Many different functions |
| Changeability | Firmware is normally difficult for a user to change | Users can install and switch applications |
| Typical hardware | Built into another device | A separate, flexible computing device |
| Examples | Washing machine controller, ABS, alarm | Laptop, PC, tablet |

## Practice

### A. CPU comparison

| Processor | Cores | Boost clock | Total cache | Approximate price |
| --- | ---: | ---: | ---: | ---: |
| AMD Ryzen 5 9600X | 6 | 5.4 GHz | 38 MB | £160 |
| AMD Ryzen 7 9800X3D | 8 | 5.2 GHz | 104 MB | £350 |
| AMD Ryzen 9 9950X | 16 | 5.7 GHz | 80 MB | £500 |

1. Identify the processor with the most cores.
2. Identify the processor with the largest cache.
3. Give one advantage of the 9950X for a highly parallel task.
4. Explain why the 9800X3D can perform very well in 3D games despite having
   a lower clock speed than the 9950X.
5. Explain why the 9950X can be faster for video rendering.

### B. Embedded system scenarios

For each device, state one input and one dedicated function:

| Device | Example input | Dedicated function |
| --- | --- | --- |
| Washing machine | | |
| Car ABS | | |
| Smart security alarm | | |
| Vending machine | | |

### C. Exam-style question

Define an instruction set. Describe two features of an embedded system and
one feature that distinguishes a general-purpose computer.

## Answers

<details>
<summary>Show answer guidance</summary>

**A.**

1. Ryzen 9 9950X has 16 cores.
2. Ryzen 7 9800X3D has 104 MB cache.
3. It has 16 cores, so suitable parallel software can use more simultaneous
   threads.
4. The 9800X3D has a larger cache and cache design that can reduce memory
   access delays, so it may perform very well in games.
5. The 9950X has 16 cores and a higher 5.7 GHz boost clock. Multi-threaded
   video-rendering software can use many cores.

**B.**

- Washing machine: input = programme button or water-level sensor;
  function = control washing, rinsing, and spinning.
- Car ABS: input = wheel-speed sensors; function = prevent wheel lock.
- Security alarm: input = door or motion sensor; function = trigger the alarm.
- Vending machine: input = button or payment reader; function = dispense the item.

</details>
