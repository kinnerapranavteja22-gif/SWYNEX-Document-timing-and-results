SWYNEX VLSI INTERNSHIP – TASK 4

Timing Observation and Simulation Results

1. Project Details

Project: Digital Controller
Tool: Xilinx Vivado
Language: Verilog HDL

2. Timing Configuration

Testbench delay: 10 simulation time units
Total test cases: 16

3. Timing Observation Table

Test Case| Start Time| End Time| Expected Output| Observed Output| Status
T01| 0| 10| 0| 0| PASS
T02| 10| 20| 0| 0| PASS
T03| 20| 30| 0| 0| PASS
T04| 30| 40| 0| 0| PASS
T05| 40| 50| 0| 0| PASS
T06| 50| 60| 0| 0| PASS
T07| 60| 70| 0| 0| PASS
T08| 70| 80| 1| 1| PASS
T09| 80| 90| 0| 0| PASS
T10| 90| 100| 0| 0| PASS
T11| 100| 110| 0| 0| PASS
T12| 110| 120| 0| 0| PASS
T13| 120| 130| 0| 0| PASS
T14| 130| 140| 0| 0| PASS
T15| 140| 150| 0| 0| PASS
T16| 150| 160| 0| 0| PASS

4. Simulation Summary

Total Cases: 16
Passed: 16
Failed: 0

5. Assumptions and Limitations

1. Each test case is applied for 10 simulation time units.
2. The design uses combinational logic.
3. No clock signal is used.
4. Testbench delay is not physical propagation delay.
5. Simulation results are based on the supplied practice data.

6. Conclusion

The digital controller was successfully simulated using Xilinx Vivado. All 16 test cases produced the expected outputs.