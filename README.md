# VUPRS FPGA IP Cores

This repository contains the AXI-Stream IP cores used by the VUPRS under-vehicle acoustic beamforming system. The cores cover the signal chain from ADC acquisition and circular buffering to beamforming pre-delay and FIR filtering, and are packaged as Vivado IP cores for integration into the system block design.

## IP Cores

| IP Core | Directory | Function | Interface |
| --- | --- | --- | --- |
| `vadc` | `vadc_1.0/` | AXI-Stream ADC controller for AD7606 acquisition | AXI4-Lite control, AXI4-Stream master, AD7606 parallel interface |
| `vcbuffer` | `vcbuffer_1.0/` | AXI-Stream BRAM circular buffer | AXI4-Lite control, AXI4-Stream slave, external BRAM interface |
| `vpdelay` | `vpdelay_1.0/` | Beamforming pre-delay unit | AXI4-Lite control, AXI4-Stream slave and master |
| `vfir` | `vfir_1.0/` | FIR filter bank | AXI4-Lite control, AXI4-Stream slave and master, external coefficient BRAM interface |

## Repository Layout

- `vadc_1.0/` - Vivado-packaged ADC controller IP core with `hdl/`, `component.xml`, `drivers/` and example designs.
- `vcbuffer_1.0/` - Vivado-packaged circular buffer IP core with `hdl/`, `component.xml`, `drivers/` and example designs.
- `vpdelay_1.0/` - Vivado-packaged beamforming pre-delay IP core with `hdl/`, `component.xml`, `drivers/` and example designs.
- `vfir_1.0/` - Vivado-packaged FIR filter bank IP core with `hdl/`, `component.xml`, `drivers/` and example designs.

## Usage

Open or package each core in Vivado through the IP catalog or its `component.xml`, then instantiate it in the system block design.

---

_Shixuan Liu 2025_
