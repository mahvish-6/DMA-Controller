# DMA Controller

A **parameterized 4-channel Direct Memory Access (DMA) Controller** written in synthesizable **Verilog**. The controller performs descriptor-based memory-to-memory data transfers with minimal CPU intervention using round-robin arbitration and interrupt-driven completion.

## Features

- **4-channel DMA architecture** supporting concurrent transfer requests.
- **Descriptor-based transfers** storing source address, destination address, transfer length, and valid status.
- **Round-robin scheduler** for fair arbitration among pending DMA requests.
- **FSM-based DMA controller** handling descriptor loading, memory read/write operations, source/destination address updates, transfer count management, and interrupt generation.
- **Handshake-based memory interface** (`mem_ready`) to emulate realistic memory latency.
- **CPU-programmable descriptors** with automatic clearing of valid bits after successful transfer completion.
- **Self-checking SystemVerilog testbench** validating reset, single-word, burst, multi-channel arbitration, zero-length descriptor, and back-to-back transfer scenarios.

---

## Using the Design

The top-level module of the design is **`dma_top`**, which integrates the descriptor table, scheduler, DMA controller, and memory model.

---

## Parameters

| Name | Default | Description |
|------|---------|-------------|
| `CHANNELS` | 4 | Number of DMA channels |
| `ADDR_WIDTH` | 32 | Address bus width |
| `DATA_WIDTH` | 32 | Data bus width |
| `LENGTH_WIDTH` | 16 | Transfer length width |
| `CHANNEL_WIDTH` | 2 | Width of channel identifier |

---

## Modules

| Module | Description |
|---------|-------------|
| `dma_top` | Top-level module integrating all DMA components |
| `descriptor_table` | Stores DMA descriptors and valid bits for each DMA channel |
| `scheduler` | Implements round-robin arbitration to select the next valid DMA request |
| `dma_controller` | FSM-based controller managing descriptor loading, data transfers, and interrupt generation |
| `simple_memory` | Behavioral single-port memory model with handshake support |

---

## Verification

The SystemVerilog testbench verifies:

- Reset behavior
- Single-word transfer
- Multi-word burst transfer
- Zero-length descriptor rejection
- Simultaneous multi-channel arbitration
- Back-to-back transfers on the same DMA channel

---

## Limitations

- Supports **memory-to-memory transfers only**.
- Uses a **behavioral single-port memory model** for simulation.
- Supports a **fixed 4-channel architecture** in the current implementation.
- Does **not** currently support standard bus protocols such as **AXI**, **AHB**, or **APB**.
