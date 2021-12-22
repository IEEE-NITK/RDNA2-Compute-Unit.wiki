- ## Header files

- #### defines.vh, vop1.vh, vop2.vh

These are the header files that the project will use to access the various instructions and constants pertaining to the instruction format.

- #### floats.vh

  This Verilog header file holds constants pertaining to floating-point operations.

- ## Verilog Files

- #### float_adder_32.v

  Top module for 32-bit floating-point adder. Its various submodules include - 

  - ##### CSA_23b.v

    (Note: name subject to change)

  - ##### fulladder.v

  - ##### FullSubtractor.v

  - ##### HalfSubtractor.v

  - ##### mux21.v

    This is a 2x1 mux.

  - ##### RightShifter.v

    A 24 bit barrel-shifter.

  - ##### subtractor_8bit.v

    8-bit subtractor for finding the difference in exponents.