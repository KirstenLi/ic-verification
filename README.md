# Asynchronous FIFO Design and Verification

A SystemVerilog-based asynchronous FIFO design and functional verification project using QuestaSim 10.6c.

## 1. Project Overview

This project implements and verifies an asynchronous First-In First-Out (FIFO) buffer operating across two independent clock domains.

The design uses binary pointers for local memory addressing and Gray-coded pointers for clock-domain synchronization. Two-stage synchronizers are implemented to transfer pointer information between the write and read clock domains.

The project focuses on RTL design, asynchronous FIFO architecture, clock domain crossing (CDC), and functional verification using SystemVerilog.

## 2. Design Specifications

| Parameter | Configuration |
|---|---|
| FIFO Type | Asynchronous FIFO |
| Data Width | 8 bits |
| FIFO Depth | 16 entries |
| Address Width | 4 bits |
| Pointer Width | 5 bits |
| Write Clock Period | 10 ns |
| Read Clock Period | 14 ns |
| Pointer Encoding | Binary + Gray Code |
| CDC Synchronization | Two-stage Synchronizer |
| Reset | Active-low asynchronous reset |
| HDL | SystemVerilog |
| Simulator | QuestaSim 10.6c |

**Total Storage Capacity:** 16 × 8 = 128 bits.

## 3. Architecture

The asynchronous FIFO consists of the following main components:

- Write Control Logic
- Read Control Logic
- FIFO Storage Memory
- Binary and Gray Pointer Management
- Cross-Clock-Domain Synchronizers
- Full and Empty Detection Logic

The write and read operations are controlled independently by their respective clocks.

<!-- Add your architecture diagram here -->
<!-- ![Asynchronous FIFO Architecture](docs/architecture.png) -->

## 4. Key Technical Concepts

- Asynchronous FIFO Architecture
- Clock Domain Crossing (CDC)
- Binary-to-Gray Code Conversion
- Two-Stage Synchronization
- FIFO Full and Empty Detection
- Pointer Wrap-around
- SystemVerilog RTL Design

## 5. Verification Environment

The verification environment is developed using SystemVerilog and includes:

| Component | Function |
|---|---|
| Testbench | Generates clocks, reset, and test scenarios |
| Driver Tasks | Generates FIFO read and write operations |
| Scoreboard | Compares expected and actual read data |
| Assertions | Checks selected design properties |
| Functional Coverage | Tracks selected stimulus and status combinations |

## 6. Verification Scenarios

The testbench includes the following test scenarios:

- Reset verification
- Basic write and read operations
- FIFO full and empty detection
- Overflow and underflow attempts
- Partial read/write operations
- Randomized traffic testing
- Data ordering and integrity checking

Additional verification improvements include concurrent read/write testing, pointer wrap-around checks, and more comprehensive assertion coverage.

## 7. Project Structure

```text
async_fifo_project/
│
├── rtl/
│   └── async_fifo.sv
│
├── tb/
│   ├── tb_async_fifo.sv
│   ├── scoreboard.sv
│   └── fifo_assertions.sv
│
├── sim/
│   └── Makefile
│
├── results/
│   ├── simulation.log
│   └── waveforms/
│
├── docs/
│   └── architecture.png
│
└── README.md
```

## 8. Simulation

The project uses QuestaSim 10.6c for RTL compilation and functional simulation.

The simulation workflow includes:

1. Compile the RTL source files.
2. Compile the scoreboard and assertion modules.
3. Load the testbench.
4. Run directed and randomized test scenarios.
5. Inspect simulation logs and waveforms.
6. Evaluate scoreboard results and functional coverage.

## 9. Future Improvements

- Improve concurrent read/write verification.
- Expand assertion-based verification.
- Enhance functional coverage.
- Add systematic pointer wrap-around testing.
- Improve randomized test reproducibility.
- Perform CDC analysis and review timing constraints.
- Explore UVM-based verification.

## 10. Scope and Limitations

This project focuses on RTL-level design and functional simulation.

Successful RTL simulation does not by itself establish formal correctness, comprehensive CDC sign-off, timing sign-off, or correctness of a synthesized physical implementation.

Simulation results and verification status should be updated based on actual execution evidence.

## Run in QuestaSim
1. Open QuestaSim and change directory to this project's `sim` folder.
2. Run `do run.do`.

Equivalent commands:
```tcl
vlib work
vlog -sv -f filelist.f
vsim -gui work.tb_async_fifo
add wave -r /*
run -all
```

## Included tests
- Reset state
- Fill FIFO and check FULL
- Attempt write while FULL
- Drain FIFO and scoreboard data-order check
- Check EMPTY and attempt read while EMPTY
- Partial write/read/refill
- Pseudo-random traffic
- Basic assertions and functional coverage

## Notes
This is an educational example, not a production-qualified CDC design. The clocks run independently, but the stimulus tasks issue operations sequentially rather than implementing fully concurrent producer/consumer agents. Full/empty flags have synchronization latency. The design assumes a power-of-two DEPTH >= 4. For production use, study CDC constraints, synchronizer placement, reset-domain strategy, metastability analysis, and more extensive verification.

