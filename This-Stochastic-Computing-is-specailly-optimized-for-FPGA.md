Welcome to the FPGA_SC wiki!

## This Stochastic Computing (SC) research is specially optimised for FPGA
If you're on this page, you've probably heard of SC. You might also have learned that an AND gate could do multiplication. This repo specifically optimises SC for FPGA implementation, and the strategy is to use a multiplexer (MUX) instead of simpler logic gates. 

MUX was used as a scaled adder in conventional SC, but the decade-old scaled output bitstream issue persists. In contrast, this research embraces it by exploiting scaling as SC multiplication while achieving zero-scaling summation, realising a perfect multiply-accumulate (MAC) operation, which is the core arithmetic for modern AI computation. Instead of treating multiplication and addition as separate arithmetic operations (with a separate AND gate for multiplication and an OR gate/parallel counter for addition), MUX-based SC unifies the MAC operation into a single MUX component, significantly reducing circuit complexity.

