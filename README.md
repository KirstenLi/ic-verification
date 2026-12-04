[README.md](https://github.com/user-attachments/files/35856037/README.md)
# Asynchronous FIFO Design and Verification

A SystemVerilog-based asynchronous FIFO design and functional
verification project using QuestaSim 10.6c.

## Project Overview

This project focuses on the design and RTL-level functional verification
of an asynchronous First-In First-Out (FIFO) buffer operating across two
independent clock domains.

The design uses binary pointers for local memory addressing and
Gray-coded pointers for clock-domain pointer synchronization. Two-stage
synchronizers are used to transfer pointer information between the write
and read clock domains. The verification environment includes directed
test scenarios, a queue-based scoreboard, SystemVerilog assertions, and
functional coverage.

The project follows an end-to-end digital design workflow:

**Requirements Analysis → Technical Research → Architecture Design → RTL
Implementation → Verification Planning → Simulation and Debugging →
Design Review**

## Design Specifications

  Parameter                 Configuration
  ------------------------- -------------------------------
  FIFO type                 Asynchronous FIFO
  Data width                8 bits
  FIFO depth                16 entries
  Address width             4 bits
  Pointer width             5 bits
  Write clock period        10 ns
  Read clock period         14 ns
  Pointer representation    Binary and Gray Code
  Pointer synchronization   Two-stage synchronizers
  Reset                     Active-low asynchronous reset
  HDL                       SystemVerilog
  Simulator                 QuestaSim 10.6c

The configured storage capacity is 16 × 8 = **128 bits**. The write and
read clocks have different periods to model independent clock domains.

## Key Technical Topics

-   Asynchronous FIFO architecture
-   Clock Domain Crossing (CDC)
-   Binary and Gray-coded pointer management
-   Two-stage pointer synchronizers
-   FIFO full and empty detection
-   Pointer wrap-around
-   SystemVerilog RTL design
-   Scoreboard-based data checking
-   Assertion-based verification
-   Functional coverage
-   Simulation waveform analysis and debugging

## Verification Environment

The testbench is organized around the following elements:

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Testbench                           Generates clocks, reset, and test
                                      scenarios

  Driver tasks                        Issues FIFO write and read
                                      operations

  Scoreboard                          Compares expected data with
                                      observed read data

  Assertions                          Checks selected design properties

  Functional coverage                 Tracks selected stimulus and status
                                      combinations

  QuestaSim                           Compiles and simulates the RTL and
                                      testbench
  -----------------------------------------------------------------------

Planned and implemented scenarios include reset, basic read/write, full
and empty conditions, overflow and underflow attempts, partial traffic,
pointer wrap-around, and randomized traffic. The detailed report records
which checks have actually been completed and which remain future work.

## Repository Structure

``` text
async_fifo_project/
├── rtl/
│   └── async_fifo.sv
├── tb/
│   ├── tb_async_fifo.sv
│   ├── scoreboard.sv
│   └── fifo_assertions.sv
├── sim/
│   └── Makefile
├── results/
│   ├── simulation.log
│   └── waveform screenshots
├── docs/
│   ├── Project_Report.md
│   └── images/
└── README.md
```

## Project Report

The complete technical analysis is available here:

**[Asynchronous FIFO Design and Verification --- Project
Report](docs/Project_Report.md)**

The report covers:

1.  Project background, objectives, and requirements
2.  Preliminary research and technical analysis
3.  Architecture and design decisions
4.  RTL implementation
5.  Verification planning and testbench development
6.  Simulation results and debugging
7.  Design review, limitations, and improvements
8.  Conclusion and future work

## Scope and Limitations

This project currently focuses on RTL design and functional simulation.
Simulation results must be reported only after the corresponding tests
have been run and reviewed.

A successful RTL simulation does not by itself establish formal
correctness, comprehensive CDC sign-off, timing sign-off, or correctness
of a synthesized physical implementation. Those activities require
additional tools, constraints, and verification evidence.

## Development Status

The report distinguishes between: - **Implemented:** present in the
current source code. - **Verified:** exercised in simulation and
supported by recorded evidence. - **Planned:** identified as a follow-up
task but not yet completed.

See the project report for the detailed status and evidence checklist.
