# Dataflow-Reconfigurable CNN Accelerator

Hardware reproduction and evaluation of the intermediate dataflow-reconfigurable CNN accelerator proposed by Kalay & Ozturk (*IEEE Micro*, 2026) and Alperen Kalay (*MS Thesis*, Bilkent University, 2024).

## Team Members
* **Shabieh Batool**
* **Ayesha Ahmed** 
* **Sarab Rehman** 

## Target Architecture Specifications
* **Technology & Clock:** TSMC 40 nm CMOS @ 50 MHz (20 ns period)
* **Precision:** 8-bit (`Int8`) inputs & weights; 32-bit partial sum / accumulator
* **PE Array Geometry:** 18 arrays × (10 rows × 9 PEs) = 1,620 PEs
* **Supported Kernels:** `3×3`, `5×5`, `7×7`, `9×9`, `11×11` (via Collector Units chaining 1 / 3 / 6 / 9 / 14 arrays)
* **Dataflows & Variants:** `WS`, `IS`, `OS`, **`WS+IS` (proposed)**, `WS+OS`, `IS+OS`, `WS+IS+OS`
* **On-Chip Memory:** 224 KB total SRAM (Input & Weight in Toeplitz form; Output in normal 2-D)

## Repository Structure
* `docs/` – M1 deliverables, block diagram, recorded tool versions
* `workloads/` – Convolutional layer parameters for AlexNet, VGG-16, LeNet, and ConvNeXt-T
* `sw_reference/` – Python/NumPy bit-exact reference model, Toeplitz converter, and dataflow selector
* `rtl/` – Synthesizable hardware description (SystemVerilog / Chisel)
* `tb/` – Cycle-accurate RTL testbenches and simulation scripts
* `synthesis/` – Cadence Genus scripts, timing constraints, and area/power reports

## Pass / Acceptance Criteria
1. Bit-exact output match against the NumPy CPU reference (`sw_reference/golden_conv.py`).
2. Kernel-size PE utilization with 18 arrays: `100% / 92.6% / 90.7% / 100% / 74.7%` (`3×3` → `11×11`).
3. Cycle count, core/chip area, and power within **±10%** of the reference targets.
