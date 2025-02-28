# AXI Interface for Tiny Tapeout 10

## Overview
This project implements a simple **AXI-like interface** on an FPGA, facilitating communication between a master (switches) and a slave (7-segment display). It uses a **4-bit address space** and **8-bit data representation**, supporting basic read and write operations to an internal memory array.

## Features
- **Memory Read/Write Operations**: Allows the master to read from or write to an internal memory array.
- **7-Segment Display**: Displays data from memory based on the last read operation.
- **AXI Handshake Signals**: Implements AXI-like control signals for communication.

---

## How It Works

### **Memory Read Operation**
1. The master asserts `ms_arvalid` (`uio_in[0]`) to initiate a read request.
2. The 4-bit address is provided via `SWM_arADDR` (`ui_in[3:0]`).
3. The module asserts `sm_arready` (`uio_out[4]`) when ready to accept the address.
4. Upon receiving `ms_rready` (`uio_in[1]`), the data from memory is output via `disp_hex_r` (`uo_out[7:0]`), and `sm_rvalid` (`uio_out[5]`) is asserted.

### **Memory Write Operation**
1. The master asserts `ms_awvalid` (`uio_in[2]`) to initiate a write request.
2. The 4-bit address is provided via `SWM_arADDR` (`ui_in[3:0]`).
3. The 4-bit data is provided via `SWM_wdata` (`ui_in[7:4]`).
4. The module asserts:
   - `sm_awready` (`uio_out[6]`) when ready to accept the address.
   - `sm_wready` (`uio_out[7]`) after successfully writing the data into memory.

### **7-Segment Display**
- The display (`disp_hex_r`, `uo_out[7:0]`) shows the data stored at the last read memory address.
- Supports numbers **0–9**.

---

## How to Test

### **Read Operation**
1. Set `ms_arvalid = 1` and provide an address via `SWM_arADDR`.
2. Assert `ms_rready = 1`.
3. Verify:
   - `sm_rvalid = 1`.
   - The display (`disp_hex_r`) matches the expected memory value.

### **Write Operation**
1. Set `ms_awvalid = 1` and provide an address via `SWM_arADDR`.
2. Provide data via `SWM_wdata` and assert `ms_wvalid = 1`.
3. Verify:
   - Memory at the specified address is updated with the data.
   - `sm_wready = 1`.

### **Verify Write by Read**
1. Perform a read operation at the same address used in the write test.
2. Confirm that the display reflects the newly written data.

---

## Expected Behavior
- Data on the 7-segment display updates correctly after read operations.
- Memory values change as expected during write operations.
- Control signals like `sm_arready`, `sm_awready`, etc., behave as per AXI protocol requirements.

---

## Technical Details
- **Clock Frequency:** 10 MHz
- **Language:** Verilog
- **Tile Size:** 1x1
- **Top Module:** `tt_um_thejesvinii_axi`
- **Source Files:**
  - `axi.v`
  - `tt_um_thejesvinii_axi.v`

---

## Pinout

| Pin Type        | Pin Name            | Description                                   |
|------------------|---------------------|-----------------------------------------------|
| **Inputs (8)**   | `ui[0:7]`          | Address (`SWM_arADDR`) and Data (`SWM_wdata`) |
| **Outputs (8)**  | `uo[0:7]`          | Data for 7-segment display (`disp_hex_r`)     |
| **Bidirectional (8)** | `uio[0:7]`    | AXI handshake signals                        |

---

This project demonstrates a compact implementation of an AXI-like interface, suitable for educational purposes and FPGA-based designs.
