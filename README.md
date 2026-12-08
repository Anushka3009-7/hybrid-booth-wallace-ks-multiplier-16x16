# hybrid-booth-wallace-ks-multiplier-16x16
16x16-bit hybrid Radix-2 Booth, Wallace tree, and Kogge-Stone multiplier in Verilog HDL using Vivado.
Architecture: Combines Radix-2 Booth encoding and a Wallace tree reduction stage with a parallel-prefix Kogge-Stone adder for fast final summation.
Verification: Tested across corner cases, negative operands, and randomized inputs using a self-checking Verilog testbench (tb_hybrid_mult16.v) with Vivado.
