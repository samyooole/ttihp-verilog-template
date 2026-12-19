# The verification loop herein


## The simulation loop
[1] Write register-transfer level (RTL) code in Verilog
[2] Use cocotb (`test/test.py`) to write a testbench for the RTL code
[3] Use Icarus Verilog, essentially a `gcc` equivalent, to 'compile' RTL and 'test' it against the testbench
[4] Pass / fail - iterate accordingly on the RTL code

## The synthesis loop
(LibreLane config / info.yml, RTL) -- synthesis (using LibreLane) --> netlist -- gate-level simulation (using LibreLane) --> pass / fail --> iterate accordingly

## The placement loop
(netlist) -- placing & routing (using LibreLane) --> GDS --> physical rules pass / fail --> iterate accordingly

## Pre-flight
Run pre-check to be eligible to be placed on the tiny tapeout shuttle, but let's not concern ourselves with this for now