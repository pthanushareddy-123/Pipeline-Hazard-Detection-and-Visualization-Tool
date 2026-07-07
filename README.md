# Pipeline Hazard Detection and Visualization Simulator for RISC Processor

## Overview

The Pipeline Hazard Detection and Visualization Simulator is a Python-based educational tool that demonstrates the execution of instructions in a 5-stage RISC pipeline. It simulates instruction flow through the Instruction Fetch (IF), Instruction Decode (ID), Execute (EX), Memory Access (MEM), and Write Back (WB) stages while detecting pipeline hazards and automatically inserting stalls to ensure correct execution.

The simulator provides a cycle-by-cycle visualization of pipeline execution, helping users understand processor behavior, instruction dependencies, and the impact of hazards on overall performance.

---

## Features

- Simulation of a 5-stage RISC instruction pipeline
- Detection of data and control hazards
- Automatic pipeline stall insertion
- Cycle-by-cycle pipeline visualization
- Performance analysis including execution cycles, stall count, and pipeline efficiency
- Interactive and educational representation of instruction flow

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib

---

## Working Principle

1. Accepts assembly-level RISC instructions as input.
2. Decodes instructions to identify source and destination registers.
3. Simulates execution through the IF, ID, EX, MEM, and WB pipeline stages.
4. Detects instruction dependencies that may cause data or control hazards.
5. Automatically inserts pipeline stalls to prevent execution conflicts.
6. Displays a pipeline timing diagram showing instruction movement across clock cycles.
7. Calculates performance metrics such as execution cycles, stall count, and pipeline efficiency.

---

## Key Concepts

- RISC Architecture
- Five-Stage Instruction Pipeline
- Data Hazards
- Control Hazards
- Pipeline Stall Insertion
- Instruction-Level Parallelism
- Processor Performance Analysis

---

## Applications

- Computer Architecture education
- Pipeline execution visualization
- Processor performance analysis
- Understanding hazard detection techniques
- Academic research and simulation
- Foundation for advanced processor design concepts

---

## Future Enhancements

- Forwarding (Bypassing) implementation
- Branch prediction techniques
- Support for larger instruction sets
- Interactive graphical user interface
- Cache memory simulation
- Multi-core pipeline simulation
- Performance comparison between different hazard resolution techniques

---

## Learning Outcomes

- Understanding pipelined processor architecture
- Implementing instruction scheduling and execution logic
- Detecting and resolving pipeline hazards
- Visualizing processor execution cycle-by-cycle
- Analyzing processor efficiency using performance metrics
- Applying Python for computer architecture simulation

---

## Conclusion

The Pipeline Hazard Detection and Visualization Simulator provides a practical approach to understanding pipelined processor execution and hazard management. By combining simulation, visualization, and performance analysis, the project simplifies complex computer architecture concepts and serves as an effective educational and research tool for studying modern processor design.

---

## Authors

- Padherla Thanusha Reddy
- C Yaswanth
- G N V Deekshitha
- K Nikhil Kumar
