SSDs are storage devices that use [[RAM#Dynamic Ram (DRAM)|DRAM]] (older ones) or non-volatile [[flash memory]] (newer ones) technologies instead of hard drive technologies.
- Eliminates the number one cause of hard drive failure: moving parts
- Typically use [[Flash memory]] and can therefore be low heat producing, reliable, quiet, secure, long-lasting, and fast.
- More expensive than [[Hard Drives]].

They are installed in laptop and desktop computers as internal or external units
- also common in tablets and mobile devices
- Used in temperature extreme environments or in situations where the drive might be jolted (can damage a [[Hard Drives|Hard Drive]])
# Writing Data

To write data, an SSD may have to do an erase operation, move data to another location, and then write the information to memory. Still, overall performance increases over a [[Hard Drives|Hard Drive]]
- Write amplification is the minimum amount of memory storage space affected by a write request. For example, if the SSD needs to write 4KB of information and the SSD has a 128KB erase block, 128KB must be erased before the 4KB can be written.
- Some SSDs clean up data blocks when the SSD is not busy.
- Writing takes longer than reading
SSDs wear down as memory is written to the same memory blocks.
- Wear leveling is a technique to erase and write data using all the memory blocks available, instead of the same memory blocks repeatedly.
- Software is used to track usage and direct write operations, and SSDs commonly have a certain amount of reserved memory blocks to use when a memory block fails.
# Structure

SSDs use a NAND structure where a 1 bit indicated that no data is stored in a particular location and a 0 bit indicates the presence of data. NAND flash memory retains data even with the power off. Two types of technologies are used with SSDs:
- A single-level memory cell (SLC) stores 1 bit in each memory cell and lasts longer than MLCs, but are more expensive.
- A multi-level memory cell (MLC) stores more than 1 bit in each memory cell and are cheaper to manufacture, but they have slower transfer speeds.
# Hybrid SSDs

A hybrid SSD or solid state hybrid drive (SSHD) provides a combination of mechanical and flash technologies.
- The flash memory contains the most frequently used data.
- If the data isn't in the flash memory, it is pulled from the slower hard drive.
- Low cost per byte because they have a little bit of really fast memory storage but also a lot of storage space with the traditional [[Hard Drives|Hard Drive]].