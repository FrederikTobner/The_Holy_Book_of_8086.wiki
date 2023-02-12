### Arithmetic instructions

| Opcode | Usage    | Description                                                                         |
|--------|----------|-------------------------------------------------------------------------------------|
| AAA    | AAA      | Adjust accumulator after addition                                                   |
| AAD    | AAD      | Adjust accumulator after division                                                   |
| AAM    | AAM      | Adjust accumulator after multipliction                                              |
| AAS    | AAS      | Adjust accumulator after subtration                                                 |
| ADC    | ADC A, B | Computes A + B + the prevoius carry and stores the result in A                      |
| ADD    | ADD A, B | Computes A + B and stores the result in A                                           |
| CBW    | CBW      | converts signed byte to word                                                        |
| CWD    | CWD      | converts signed byte to double word                                                 |
| DAA    | DAA      | decimal adjust accumulator                                                          |
| DAS    | DAS      | decimal adjust accumulator after subtraction                                        |
| DEC    | DEC A    | Decrements the value in the specified register by one                               |
| DIV    | DIV X    | Computes AX / X and stores the result in AX and the remainder in DX                 |
| DIV    | DIV X    | Computes signed division AX / X and stores the result in AX and the remainder in DX |
| INC    | INC A    | Increments the value in the specified register by one                               |
| MUL    | MUL X    | Computes AX * X and stores the result in AX                                         |
| NEG    | NEG X    | Negates / stores the 2's complement of the register value in the register           |
| SBB    | SBB A, B | Computes A - B - the prevoius carry and stores the result in A                      |
| SUB    | SUB A, B | Computes A - B and stores the result in A                                           |

### Logical instructions