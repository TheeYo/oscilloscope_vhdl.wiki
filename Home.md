# Welcome to the oscilloscope_vhdl wiki!

This hobby project is used as a project to learn FPGA programming and environment (language, programming tools, testing methodology) for the author. This development was done using the [Terasic DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=165&No=836&PartNo=1) development board. This projects is shared so others may benefit from it.

## Overview of functionality
Roughly it is an oscilloscope:
* read using the ADC @450 [kS/s], input is 0-4,095 [V]
* store in a buffer containing samples for 1 line of display
* output to screen via VGA (1440x900), using a standard PLL IP block to generate correctly timed signals
* set the X-axis timing (2[s/div] to 200[us/dev] )
* trigger detection using a manually or automatic set trigger level, switchable up or down
* show info about the signal (current frequency, min/max/acutal value) on 7-segmented display
And also some simple signal generation:
* 50% duty cycle block generation on different frequencies: 1, 10 and 100 [Hz] and 1, 10 and 100 [kHz]

Possible extensions/improvements:
* add a second input signal and support X vs Y display
* use a big screen buffer to make the VGA module more generic

## Tooling overview
The following tools are used:
* Sigasi studio 4.2 for VHDL code editing
* Model_sim_ FPGA starter edition 10.5b for syntax checking and simulation
* Quartus II 18.1 for synthesis and deployment on the DE1 board
* LTspice XVII for some analogue signal investigation (not used much)
All are free versions

## VHDL vs Verilog
VHDL and Verilog are the two most-used languages for FPGA programming. I started with Verilog after some investigation on internet, but changed that to VHDL because the syntax is much more clear/logical to me.

## Tips for tool usage
* Set the VHDL code version to VHDL 2008
* Quartus is slow in giving syntax feedback - for that Sigasi is used first (easy editing), and Modelsim (improved syntax checking wrt. Sigasi and optionally testing)
