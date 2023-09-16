Random Access Memory
- Found on adapters (such as [[GPU]]s)
- Can be changed out and upgraded
- Volatile (data goes away when power is removed)
- Holds actively running applications
- Found on motherboards (removable or non-removable (used on laptops))
- Stores part of the running operating system

Most memory on a motherboard is DRAM, but a small amount of SRAM is used for the cache
# Dynamic Ram (DRAM)

Less expensive than SRAM but slower
- The 1s and 0s inside the chip must be refreshed
- Over time the charge, which represents the information inside a DRAM chip, leaks out
- The information is periodically rewritten to the chip by the refresh process, it occurs during other processing, it is one of the reasons that it is slower than SRAM.
# Static RAM (SRAM)

- It can be found inside the processor, outside the processor inside the housing, or sometimes on the motherboard.
- Also known as [[cache]] memory.
- Holds the most frequently used data, so the [[CPU]] doesn't have to return to the slower DRAM chips to obtain the data.
# Memory module types

| Technology               | Explanation                                                                                                                                                                                                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Synchronous DRAM (SDRAM) | Performs very fast burst memory access. New memory addresses are placed on the address but before the prior memory address retrieval and execution is complete. SDRAM synchronizes its operation with the CPU clock signal to speed up memory access. Used with DIMMs. |
| Double data rate (DDR)   | Developed from SDRAM technology, DDR memory can send twice as much data as the older PC133 SDRAM because data is transmitted on both sides of the clock signal                                                                                                         |
| DDR2                     | Uses 240-pin DIMMs and is not compatible with DDR.                                                                                                                                                                                                                     |
| DDR3                     | Upgrade from DDR2 (8-bit prefetch buffer compared to 4-bit in DDR2). Uses 240-pin DIMMs and is not backwards compatible. Better supports multi-core processor-based systems and more efficient power utilization.                                                      |
| DDR3L                    | A DDR3 module that runs at a lower voltage (1.35V) than the 1.5V or higher DDR/DDR2/DDR3 modules. Lower voltage means in consumes less power.                                                                                                                          |
| DDR4                     | Operates at a lower voltage and faster speeds than DDR3 modules. Uses 288-pin DIMMs and is not backward compatible. Up to 512GB on a single module.                                                                                                                    |
| DDR4L                    | Uses a lower voltage (1.05V) than a standard DDR4 module.                                                                                                                                                                                                              |
| Rambus DRAM (RDRAM)      | Developed by Rambus, Inc. Packaged in 184-pin RIMMs. Must be installed in pairs with dual- and quad-channeled motherboards. All memory slots must be filled because the memory banks are tied together.                                                                                                                                                                                                                                                                       |

The type of RAM module and maximum RAM speed is determined by the [[chipsets]].
# Memory Features

| Feature                             | Explanation                                                                                                                                                                                                                                                           |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parity                              | A method for checking data accuracy                                                                                                                                                                                                                                   |
| Non-parity                          | Chips that do not use any error checking                                                                                                                                                                                                                              |
| Error correcting code (ECC)         | An alternative to parity checking that uses a mathematical algorithm to verify data accuracy. Can detect up to 4-bit memory errors and correct 1-bit memory errors. Uses in higher-end computers and network servers.                                                 |
| Unbuffered memory                   | The opposite of registered memory, used in low- to medium-powered computers. Faster than registered or fully buffered memory.                                                                                                                                         |
| Buffered memory (registered memory) | Buffered memory modules have extra chips (registers) near the bottom of the chip that delay all data transfers by one clock tick to ensure accuracy. They are used in servers and high-end computers.                                                                 |
| Serial presence detect              | The module has an extra EEPROM that holds information about the DIMM (capacity, voltage, refresh rates, and so on). The BIOS/UEFI uses the data for best performance.                                                                                                 |
| Single-sided memory                 | A memory module that has one "bank" of memory and 64 bits are transferred out of the memory module to the [[CPU]]. Also known as single-banked memory.                                                                                                                |
| Double-sided memory                 | A single module developed in a special way so that it contains two memory modules in one container (two banks). Data is still sent to the [[CPU]] 64-bits at a time. It is a way to have more banks of memory on the motherboard without requiring more memory slots. |
| Dual-voltage memory                 | A module that can operate at a lower voltage level if the motherboard supports this feature.                                                                                                                                                                          |
| Extreme memory profile              | A type of module that allows the BIOS to configure voltage and timing settings in order to overclock the memory.                                                                                                                                                                                                                                                                      |

Memory features are determined by the motherboards [[Chipsets]].

# Monitoring memory usage in windows

In task manager, you can monitor the usage of your computer's components. You can see this in the performance tab. In the section titled "memory composition" composed of 4 sections.
- In use: Amount of memory currently being used
- Modified: Memory that holds data that must be written to the drive before the memory location can be used by something else
- Standby: amount of memory that is cached and currently not in use
- Free: Available memory to be used