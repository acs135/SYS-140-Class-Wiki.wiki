The 1s and 0s must travel from one place to another inside the processor, as well as outside to other chips. The lines that facilitate that travel are called buses.

| ![[Bus lane performance chart.png]] | ![[CPU diagram.png]] | 
| ----------------------------------- | -------------------- |

# Internal Data Bus (System Bus)

The electronic lines inside the [[CPU]] are known as the internal data bus, or system bus. The [[word]] size and the number of lines in the internal data bus are equal, so on a processor with a 16-bit [[word]] size, there would be 16 separate lines for the internal data bus.

Processors also have pipelines (separate internal [[buses]]) that operate simultaneously. Processors will also try and break tasks up into as many steps as possible because when one part of the processor finishes a step it can start on the next one.
# External Data Bus (External Data Path)

The external data bus connects the processor to adapters, keyboards, mice, hard drives, and other devices. You can see the external data lines by looking between the expansion slots on the motherboard.
# Dual Independent Bus

Accessing L2 cache ([[CPU]]) and motherboard components was a bottleneck in older systems because the [[CPU]] used the same bus to communicate with RAM and other motherboard components as it did with L2 and motherboard cache. With dual independent bus (DIB), two buses are used: a back side bus and a front side bus.
- The back side bus connects the [[CPU]] to the L2 cache
- The front side bus connects the [[CPU]] to the motherboard components
![[Dual Independent Bus.png]]