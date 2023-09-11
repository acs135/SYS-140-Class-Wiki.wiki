At the heart of every computer is a special motherboard chip called the central processing unit (CPU). It executes instructions, performs calculations, and coordinates input/output operations.

Processors come in a variety of speeds, measured in gigahertz (GHz). Hertz is a measurement of cycles per second. One gigahertz (1 GHz) is 1 billion cycles per second.

The number of bits processed at one time is the processor's register size ([[word]]) Today's CPUs have register sizes of 64 or 128 bits.

[[Threading Technology]] is used to increase processor efficiency.

The CPU works in conjunction with the [[Chipsets]] on the motherboard.
# Parts of the CPU

![[CPU diagram.png]]

- Processors use [[buses]] to move 1s and 0s around internally and externally.
- The processor has a unit called the arithmetic logic unit (ALU), which does all the calculations and comparison logic that the computer needs. ([[Boolean Values and Logic]])
- The control unit coordinates activities inside the processor.
- The I/O unit manages data entering and leaving the processor.
- The registers in the CPU make up a high-speed storage area before the bits are processed.
# Memory

Cache memory is a very fast type of memory designed to increase the speed of processor operations. Cache provides very fast access to data for the CPU. If the information is not in the cache, it then checks the ram, if it's not there it then retrieves the data from the hard drive.

| Type     | Explanation                                                                         |
| -------- | ----------------------------------------------------------------------------------- |
| L1 cache | Cache memory integrated into the processor                                          |
| L2 cache | Cache in the processor packaging, but not part of the CPU; also called on-die cache |
| L3 cache | Usually found in the more powerful processors and can be located in the CPU housing (on-die) or on the motherboard                                                                                    |

![[CPU Memory Access.png]]

The motherboard generates a clock signal that is used to control the transfer of 1s and 0s to and from the processor. Data may be sent once or multiple times during a cycle. Modern computers send data to the processor 4 times every cycle.
# Multi-Core 

A multicore processor combines multiple CPUs into a single unit. Early multi-core processors accessed memory through a shared memory controller, today each core has its own memory controller built in.

| Legacy:                                      | Modern:                                       |
| -------------------------------------------- | -------------------------------------------- |
| ![[Legacy Multi-core.png]] | ![[Modern Multi-core.png]] | 

# Integrated [[GPU]]

Some CPU models have a GPU built in. With an integrated [[GPU]], an external video card with a [[GPU]] is not required, graphical data is processed quickly with reduced power consumption. Integrated [[GPU]]s aren't always used for graphics, but instead to increase system performance.

| ![[Integrated GPU.png]] | ![[Integrated GPU workload.png]] |
| -------------------------------------------- | -------------------------------------------- |

# CPU Cooling

| Method                               | Description                                                                                                                                                                                                                                                                                              |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Heat Sink                            | A block of metal (aluminum or copper), metal bars, or metal fins that attach to the top of the processor or other motherboard components. Heat from the processor is transferred to the heat sink and then blown away by the air flow throughout the computer case.                                      |
| Fan                                  | Fans can be attached to the processor, beside the processor, and in the case.                                                                                                                                                                                                                            |
| Thermal paste or thermal pad         | Thermal paste, compound, or grease is applied to the top of the processor before a heat sink is attached. Some heat sinks and fans come pre-applied. A thermal pad provides uniform heat dispersion and lies between the processor and the heat sink.                                                    |
| Liquid Cooling                       | Liquid is circulated through the system, including through a heat sink that is mounted on the CPU. Heat from the processor is transferred to the cooler liquid. The now-hot liquid is transported to the heat sink and released outside the case. CPU temperature remains constant, no matter the usage. |
| Phase-change cooling (Vapor Cooling) | Expensive option that uses a technique similar to a refrigerator. A gas is converted to a liquid that is converted back to gas.                                                                                                                                                                          |
| Heat Pipe                            | A metal tube used to transfer heat away from an electronic component                                                                                                                                                                                                                                     |
| Passive Cooling                      | Passive cooling involves no fans, so a heat sink that does not have a fan attached is known as a passive heat sink.                                                                                                                                                                                      | 

CPU with heat sink and fan attached:
![[CPU with heat sink and fan attached.png]]