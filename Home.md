Welcome to the FPGA_SC wiki!

## This Stochastic Computing (SC) research is specially optimised for FPGA
If you're on this page, you've probably heard of SC. You might also have learned that an AND gate could do multiplication. This repo specifically optimises SC for FPGA implementation, and the strategy is to use a multiplexer (MUX) instead of simpler logic gates. 

MUX was used as a scaled adder in conventional SC, but the decade-old scaled output bitstream issue persists. In contrast, this research embraces it by exploiting scaling as SC multiplication while achieving zero-scaling summation, realising a perfect multiply-accumulate (MAC) operation, which is the core arithmetic for modern AI computation. Instead of treating multiplication and addition as separate arithmetic operations (with a separate AND gate for multiplication and an OR gate/parallel counter for addition), MUX-based SC unifies the MAC operation into a single MUX component, significantly reducing circuit complexity.

Here is the comparison of conventional SC to the MUX-based SC.

1) It is more resource-efficient than any former SC architecture. MUX configuration is highly flexible on the Xilinx LUT6 FPGA architecture. Suppose the MUX2 multiplier stream is shared, especially in highly parallel SC MMAC circuits. Then, an LUT6 could fit two MUX2s implemented as LUT(5:2) (maximum size allowed on Xilinx FPGA), effectively doubling the LUT6 logic density. A single LUT6 could only fit dual two-input AND gates, i.e., two SC multiplication per LUT6 logic density. In contrast, a LUT6 could fit MUX4, i.e., four SC MAC (multiply and add) per LUT6, more than doubling the FPGA fabric utilisation efficiency.

2) It achieved a maximum 32x stochastic stream reduction as a pre-accumulator. It partially aggregates the stochastic bitstream before feeding it to the PC/APC (parallel counter/approximate parallel counter), resulting in two-stage accumulation. A single MUX16 SC MMAC (costs 4 LUT6s) is functionally equal to 16 AND gates (costs 8 LUT6s) and 16 input APC (costs another 8 LUT6s), reducing the overall LUT resource usage by 75% of the conventional SC. Most importantly, it addresses the inefficiency of large-scale bitstream aggregation in almost all prior literature. Aggregating 32 bitstreams would require two APCs in conventional SC (costing 32 LUTs, including AND gate multipliers). In contrast, MUX is highly flexible. A complex combination still uses >50% less LUT than the conventional SC approach. The PC/APC is needed only if there is more than one MUX output. Instead of limiting the summing capacity to 16 inputs, each PC/APC can now expand their summing capacity to a maximum of 32x16=512 bitstreams with MUX32, improving the SC scalability.

3) It eradicated the SC scaled-adding precision loss problem. The conventional SC MUX2 scaled adder halved the summation, requiring a double SC run length to preserve precision, increasing overall SC latency. In contrast, this method never scales the summation. Most SC literature separated the arithmetic logic of multiplication and addition. This method promoted the MUX’s inherent input scaling property (the root cause of the scaled-adding problem) as the SC multiplier, enabling first-stage accumulation at native precision and improving SC adder accuracy at a much shorter run length. Since it reduced bitstream counts by 50-97% in advance, tiny PCs could perform binary-accurate second-stage accumulation, realising perfectly scaling-free MAC operation. If the number of smaller dot products increases as the CNN layers deepen, more dot products could fit into a single MUX, favouring the MUX. Hence, it could only get more efficient with deeper or wider convolution.

4) It could MAC 32 parallel stochastic streams with just five broadcasted multiplier streams (>6x wire count reduction of the conventional SC), reducing place and route congestion in the FPGA. The separation of the multiplier bitstreams makes the architecture extremely scalable on FPGA. The MUX selector stream could be shared across all parallel scan windows of the respective CNN filter. Thus, the efficiency could only increase as it gains more parallelisation, favouring the CNN algorithm.

More details and an explanation can be found in my video.
https://youtu.be/QlbzdmAUBvA

| Methods | LUT6 count | LUT6 config | LUT6 function | I/O | multiplier bus | comment|
|---------|-----------|------------|--------------|-----|-----------|------|
| Conventional AND                 | 1 | (2:1) | AND | 1:1 | 1 | |
|                                  | 1 | (4:2) | AND | 2:2 | 2 | no accumulation |
|                                  | 2 | (4:2) | AND | 4:4 | 4 | no accumulation |
|                                  | 4 | (4:2) | AND | 8:8 | 8 | no accumulation |
|                                  | 8 | (4:2) | AND | 16:16 | 16 | no accumulation |
|                                  | 16 | (4:2) | AND | 32:32 | 32 | no accumulation |
| OR-based MAC with Unary coding   | 1 | (2:1) | AND | 1:1 | 1 | |
|                                  | 1 | (4:2) | AND + OR | 2:1 | 2 | with accumulation |
|                                  | 2 | (4:2) | AND + OR | 4:1 | 4 | with accumulation |
| MUX-based MAC                    | 1 | (2:1) | AND | 1:1 | 1 | |
|                                  | 1 | (3:1) | MUX2 | 2:1 | 1 | with accumulation |
|                                  | 1 | (5:2)* | MUX2 | 4:2 | 1 | with accumulation |
|                                  | 1 | (6:1) | MUX4 | 4:1 | 2 | with accumulation |
|                                  | 2 | (6:1) | MUX8 | 8:1 | 3 | + CLB F7MUX |
|                                  | 4 | (6:1) | MUX16 | 16:1 | 4 | + CLB F8MUX |
|                                  | 8 | (6:1) | MUX32 | 32:1 | 5 | + CLB F9MUX or 1 extra LUT6 |

*when the multiplier stream is shared

![image](https://raw.githubusercontent.com/hinata9276/FPGA_SC/refs/heads/main/MATLAB(new)/MNIST_SC/images/fig7xx.png)