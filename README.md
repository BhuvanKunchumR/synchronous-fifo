# Parameterized Synchronous FIFO in Verilog

## Overview
A synthesizable, parameterized synchronous First-In First-Out (FIFO) memory buffer implemented in Verilog HDL. The design supports configurable data width and memory depth with full and empty status flags.

## Architecture
- **Memory Array:** Dual-port register array parameterized by `DATA_WIDTH` and `DEPTH`.
- **Pointer Logic:** Uses `(ADDR_WIDTH + 1)`-bit read and write pointers to distinguish between full and empty states without sacrificing a memory slot.
  - **Empty Condition:** `wr_ptr == rd_ptr`
  - **Full Condition:** MSBs differ while lower address bits match.
- **Reset:** Asynchronous active-low reset (`rst_n`).

## Repository Structure
- `src/sync_fifo.v` — Synthesizable RTL module
- `tb/tb_sync_fifo.v` — Simulation testbench covering full-write and full-read sequences

## Simulation
Compatible with ModelSim, Vivado Simulator, Verilator, or Icarus Verilog:

```bash
iverilog -o fifo_sim src/sync_fifo.v tb/tb_sync_fifo.v
vvp fifo_sim
gtkwave sync_fifo.vcd
