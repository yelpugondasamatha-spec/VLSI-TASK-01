TASK-04

The following links contain the reference materials for Task 04.

1. Task 04 Reference Document: "View File" (https://drive.google.com/drive/folders/1g1sVWVPNtzTFPTHnfAH1_Xyn9RbndJPI?usp=sharing)

2. Validation File: "View File" (https://docs.google.com/spreadsheets/d/1AnQQnyDUeT5bSuSrspOVdffuNQUtj3CwabC2X-VDRWY/edit?usp=sharing)


 Decisions Based on Timing Waveforms

- Normal Operation: When reset is LOW and enable is HIGH, the controller checks the input values and produces the expected output.
- Missing Input: When input B is given an unknown value (X), the waveform helps observe how the controller responds to an invalid or unknown input.
- Reset Priority: When reset is HIGH, the controller gives priority to the reset condition, regardless of the other input values.
- Output Verification: The output waveform is observed to verify whether the controller behaves according to the designed logic.
- Timing Analysis: The waveform shows the changes in input and output signals at different time intervals.



Limitations

- The design is tested only through simulation and is not physically implemented on hardware.
- Unknown input values (X) may affect the output and require additional handling.
- Only a limited number of test cases are considered.
- The simulation does not cover all possible input combinations.
- Real-time hardware delays and power consumption are not analysed.

RESULT:

The Digital Controller was designed and tested using Verilog HDL simulation.

The timing waveforms demonstrate the changes in reset, enable, input A, input B, and output Y signals over time. The simulation helps verify normal operation, unknown input handling, and reset priority.

Thus, the project demonstrates the basic working and functional behaviour of a Digital Controller using Verilog HDL.
