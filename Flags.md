
| Name                      | Description                                                                                                                   |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| CF (Carry Flag)           | Signals an overflow after a arithmetic operation                                                                              |
| SF (Sign Flag)            | Set if the result of an arithmetic operation is negative                                                                      |
| ZF (Zero Flag)            | After any arithmetical or logical operation if the result is 0 (00)H, the zero flag becomes set                               |
| AC (Auxiliary Carry flag) | This flag is used in the BCD number system                                                                                    |
| PF (Parity flag)          | If the result of an arithmetic or logical operation has even parity this flag is set                                          |
| O (Overflow flag)         | This flag will be set if the result of a signed operation is too large to fit in the number of bits available to represent it |

#### Control Flags

| Name                      | Description                                                                                                                   |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| D (Directional Flag)      | Signals an overflow after a arithmetic operation                                                                              |
| I (Interrupt Flag)        | Set if the result of an arithmetic operation is negative                                                                      |
| T (Trap Flag)             | Used for on-chip-debugging. Setting the flag puts the 8086 into single step mode                                              |