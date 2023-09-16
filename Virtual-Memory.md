A method of using hard drive space as if it were [[RAM]].
- Allows the operating system to run larger applications that are loaded simultaneously.
- The amount of hard drive space used is dynamic
# Swap File

A swap file is a block of hard drive space that applications use like [[RAM]]. Other names include page file and paging file.
- The swap file should be placed on the fastest hard drive
- It is best to keep the file on a hard drive that does not contain the operating system

32-bit Windows uses 32-bit demand-paged virtual memory, and each process gets 4GB of address space divided into two 2GB sections. One 2GB section is shared with the rest of the system, while the other is reserved for one application. The memory space is divided into 4KB blocks called pages. The operating system allocates as much available [[RAM]] as possible to an application. Then the operating system swaps or pages the application to and from the temporary swap file as needed.

| ![[Virtual memory 1.png]] | ![[Virtual memory 2.png]] | 
| -------------------------------------------- | -------------------------------------------- |
