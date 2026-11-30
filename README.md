# Dataflow-Reconfigurable CNN Accelerator

Hardware reproduction and evaluation of the intermediate dataflow-reconfigurable CNN accelerator proposed by Kalay and Ozturk.


## References

1. A. Kalay and O. Ozturk, *Dataflow-Reconfigurable CNN Accelerator Design*, IEEE Micro, 2026.
2. A. Kalay, *Reconfigurable CNN Accelerator Design Using Dataflow Analysis*, M.S. Thesis, Bilkent University, 2024.

## Team Members

- Shabieh Batool
- Ayesha Ahmad
- Sarab Rehman

## Project Overview

This project aims to reproduce and evaluate a reconfigurable CNN accelerator based on systolic arrays. It focuses on implementing and analyzing different dataflow strategies to study their impact on computational performance and hardware resource utilization.

## Reference Architecture Specifications

- **Technology:** TSMC 40 nm CMOS
- **Operating Frequency:** 50 MHz
- **Precision:** 8-bit INT8 inputs and weights; 32-bit partial sums
- **PE Arrays:** 18 arrays, each containing 10 × 9 PEs
- **Total PEs:** 1,620
- **Supported Kernels:** 3×3, 5×5, 7×7, 9×9, 11×11
- **Dataflow Configurations:** WS, IS, OS, WS→IS(proposed), WS→OS, IS→OS, WS→IS→OS

## Repository Structure

docs/ – Project documentation and architecture diagrams.

rtl/ – Hardware design source files.

testbench/ – Testbenches for RTL verification.

sim/ – Simulation scripts and configurations.

constraints/ – Timing and FPGA constraints.

scripts/ – Utility and automation scripts.

reports/ – Synthesis and implementation reports.

results/ – Simulation and evaluation results.

references/ – Research papers and related references.

## Implementation & Evaluation

- Study and analyze the reference architecture.
- Develop software reference models.
- Implement the accelerator architecture and dataflow configurations.
- Verify functionality through RTL simulation.
- Evaluate execution cycles, area, power, and timing.
- Compare implementation results with the reference research.

## Tools & Technologies

- Chisel / SystemVerilog
- Python and NumPy
- RTL Simulation Tools
- Cadence Genus
- OpenRAM and SPICE
- Git and GitHub

## Project Status

**Current Phase:** Research Analysis and Architecture Development.

Implementation and evaluation results will be updated as the project progresses.
