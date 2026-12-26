SWYNEX VLSI Design Internship

Task 03 – Simulate Testbench

1. Project Overview

This project is part of the SWYNEX Technologies VLSI Design Internship. The main purpose of this task is to simulate a digital controller using Verilog HDL and verify its logical behavior through a testbench.

2. Project Goals

- Understand the digital controller design.
- Develop a Verilog testbench.
- Simulate different input combinations.
- Compare expected and observed outputs.
- Verify normal and invalid input conditions.
- Record validation results and simulation evidence.

3. Software and Tools

The following tools are used:
- Verilog HDL
- EDA Playground
- Icarus Verilog
- GitHub
- Text editor

4. Signal Description

Signal| Function
Reset| Controls the reset condition
Enable| Enables controller operation
Input A| First data input
Input B| Second data input
Output Y| Controller output

5. Logic Design

- The Boolean equation for the digital controller is:
- Y = NOT(Reset) AND Enable AND A AND B
- The output becomes HIGH when Reset is LOW and all other inputs are HIGH.
- For every other valid binary input combination, the output remains LOW.

6. Testbench Design

A Verilog testbench is created to verify the digital controller.

The testbench performs the following operations:
- Initializes the input signals.
- Applies different input combinations.
- Calculates the expected output.
- Compares expected and observed outputs.
- Displays PASS or FAIL messages.

All 16 possible binary input combinations are tested.

7. Implementation Procedure

The following activities were completed:
1. Reviewed the previous task's digital controller design.
2. Identified the input and output signals.
3. Developed the Verilog testbench.
4. Applied all 16 binary input combinations.
5. Tested normal input conditions.
6. Tested missing input conditions.
7. Tested constraint violation conditions.
8. Compared expected and observed outputs.
9. Recorded simulation results.
10. Captured simulation output as evidence.

8. Validation and Testing

Three validation scenarios were considered:
- Normal input condition – Expected output: 1.
- Missing input condition (X) – Expected output: X.
- Constraint violation (Z) – Expected output: X.

The simulation produced the expected results for all validation scenarios.

Simulation Summary:
- Total checks: 19
- Passed: 19
- Failed: 0

9. Design Assumptions

- Reset is considered active HIGH.
- The controller is treated as combinational logic.
- All normal inputs are expected to be binary (0 or 1).
- X represents an unknown input in simulation.
- Z represents a high-impedance input in simulation.
- The output follows the defined Boolean expression.

10. Project Limitations

- This task focuses on testbench simulation.
- No physical hardware testing is included.
- X and Z conditions are simulation-based checks.
- Results depend on the defined logic and testbench inputs.

11. Final Outcome

- The digital controller testbench was successfully developed and simulated as part of the SWYNEX Technologies VLSI Design Internship.
- All 16 binary input combinations and three additional validation scenarios were checked. The simulation reported zero failures, confirming that the observed outputs matched the expected logical behavior.
