![](https://github.com/FrederikTobner/The_Holy_Book_of_8086/blob/master/images/8086Architecture.png)

### Bus interface unit

The BIU provides the 8086 with acces to external memory and I/O devices and with a 6 Byte prefetch queue. This is because the biggest instruction that the microprocessor can process has a size of 6 Bytes. The BIU also contains 5 register, 4 for the storing the address of the segment and one for the offset. The register are 16-bit registers, but the data bus has a width of 20 bit. The formular for calculating the physical address is:

Physical Address = Segment Address x 10H + Offset Address

### Control Unit

The Control unit decodes the instructions stored in the pre-fetch-Queue.

### Execution Unit

The execution unit contains the general purpose registers AX, BX, CX and DX.