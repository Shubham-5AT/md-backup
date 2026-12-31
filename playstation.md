---
icon: lucide:Airplay:default
---
[https://www.copetti.org/writings/consoles/playstation/](https://www.copetti.org/writings/consoles/playstation/)

### Cpu - **Sony CXD8530BQ**

it was a system on a chip (SOC)

SOC - compresses all of a ***system's*** required components onto one piece of silicon

##### History -

early 90s - 8bit processor were already faded and 16 bits were introduced

many newer types of cpu designs were introduced

Eg - MIPS,PowerPC,ARM

All these processors were following one common thing -" **Reduced Instruction Set Computer (RISC)"**

one RISC rule allowed hardware designers to **simplify the** **circuitry** responsible for executing instructions and then **enchance it with parallelism techniques**.

> **circuitry -** interconnected system of electrical paths and components that lets electricity flow to store, move, and process data

**RULE - RISC architecture requires memory access and calculations to happen in seperate instructions.THEY CANT MIX MEMORY ACCESS**

##### MIPS -

it was originated from the eagerness of its founders which keen to turn their research into physical processors.

Their debut CPU i.e. **MIPS R2000** is first commerical CPU to implement RISC design

In 1987 Silicon Graphics Incorporation (SGI) started using MIPS processors in their [computers.](https://computers.it/)

SGI was influential force in that time in the market and development of ***hardware accelerated vertex pipeline***

> hardware accelerated vertex pipeline: earlier cpu handled graphical calculations later SGI introduced new hardware to handle it and reducing cpu workload

After this MIPS started **licensing its CPU designs and allowing them to customize and manufacture thier own processors**

| R3000A: A cheaper, budget-friendly CPU. |
| --------------------------------------- |
| R4000: A more powerful, flagship CPU.   |

##### Back To Sony -

sony designed their audio and graphics chips in house but still needed chips to run these.

It had to be powerful enough.

Sony commissioned LSI to build their CPU package.

They selected CW33000 and changed some bits and integrated it with other blocks to form chip you find today in PlayStation motherboard



##### Core -

CPU runs at 33.87hz

Works on 32 bit data and does multiplication and division

**32 general-purpose registers =** Fast storage inside the CPU

**2 special registers =** Store multiplication/division results.

**32-bit data bus =** Transfers data between components

Main Bus

Sub Bus

**BUI =** Bridges the buses and manages communication with components.

**32 bit address bus =** Can address up to 4 GB of memory

**5 stage pipeline =** allows cpu to work on mutiple instructions simultaneously

**4kb instructions cache =** Stores frequently used instructions for faster access

**No data cache =** it has 1kb of fast memory called **Scratchpad** used for quick data storage



##### Taking over CPU -

At certain points, any subsystem requires large chunks of data at a fast rate.However Cpu cant always keep up

For this reason CD-ROM controller, MDEC, GPU, SPU and the parallel port are granted access to a dedicated **DMA controller** whenever they require it.

>
> CD-ROM: Compact Disc Read-Only Memory  
> MDEC: Motion Decoder (Motion Decompression)  
> GPU: Graphics Processing Unit  
> SPU: Sound Processing Unit  
>

DMA takes over main bus to peform data transfer

Once the DMA kicks in, the CPU is unable to access the main bus

##### System Control Coprocessor -

identified as CP0

common blocks found in MIPS CPUs

In R3000 system CP0 governs how caches implements

Also handles - interrupts, exceptions and breakpoints

**R4000:** Later added an **MMU (Memory Management Unit)** and **TLB (Translation Lookaside Buffer)** to provide advanced memory management

##### GTE( **Geometry Transformation Engine)-**

specialised math processor that accelerates vector and matrix calculations.

provides useful operations for 3D graphics, such as:

Matrix or vector multiplication, addition, and vector square.

Perspective transformation (used for 3D projections).

Outer product of two or three vectors (the latter is used for clipping).

Many interpolation functions that use different parameters.

Depth cueing and colour value derived from a light source (used for lighting and colour operations)

##### Motion Decoders(MDEC)

it decompresses ‘**macroblocks**’ into a format the GPU can understand.

A **macroblock** is a data structure containing an image encoded similarly to JPEG.

can compute 9000 macroblocks per sec enabling to stream a 320 x 240 px **Full-Motion Video** (FMV) at 30 frames per second.

DMA is used to transfer compressed data through the CD-ROM, RAM, and MDEC
