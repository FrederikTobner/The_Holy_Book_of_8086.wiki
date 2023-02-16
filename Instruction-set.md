### Arithmetic instructions

| Opcode | Usage    | Description                                                                         |
|--------|----------|-------------------------------------------------------------------------------------|
| AAA    | AAA      | Adjust accumulator after addition                                                   |
| AAD    | AAD      | Adjust accumulator after division                                                   |
| AAM    | AAM      | Adjust accumulator after multipliction                                              |
| AAS    | AAS      | Adjust accumulator after subtration                                                 |
| ADC    | ADC A, B | Computes A + B + the prevoius carry and stores the result in A                      |
| ADD    | ADD A, B | Computes A + B and stores the result in A                                           |
| CBW    | CBW      | Converts signed byte to word                                                        |
| CWD    | CWD      | Converts signed byte to double word                                                 |
| DAA    | DAA      | Decimal adjust accumulator                                                          |
| DAS    | DAS      | Decimal adjust accumulator after subtraction                                        |
| DEC    | DEC A    | Decrements the value in the specified register by one                               |
| DIV    | DIV X    | Computes AX / X and stores the result in AX and the remainder in DX                 |
| DIV    | DIV X    | Computes signed division AX / X and stores the result in AX and the remainder in DX |
| INC    | INC A    | Increments the value in the specified register by one                               |
| MUL    | MUL X    | Computes AX * X and stores the result in AX                                         |
| NEG    | NEG X    | Negates / stores the 2's complement of the register value in the register           |
| SBB    | SBB A, B | Computes A - B - the prevoius carry and stores the result in A                      |
| SUB    | SUB A, B | Computes A - B and stores the result in A                                           |

### Logical instructions

| Opcode | Usage     | Description                                                                         |
|--------|-----------|-------------------------------------------------------------------------------------|
| AND    | AND A, B  | Performs a bitwise AND operation (with A and B) and stores the result in A          |
| NOT    | NOT A     | Inverts A and stores the result in A (1's complement)                               |
| OR     | OR A, B   | Performs a bitwise OR operation (with A and B) and stores the result in A           |
| RCL    | RCL A, B  | Rotates all bits in A to the left along with carry flag B times                     |
| RCR    | RCR A, B  | Rotates all bits in A to the right along with carry flag B times                    |
| ROR    | ROR A, B  | Rotates all bits in A to the right B times                                          |
| ROL    | ROL A, B  | Rotates all bits in A to the left B times                                           |
| SHL    | SHL A, B  | Shifts each bit in A to the left B times and 0 is stored at LSB position            |
| SHR    | SHR A, B  | Shifts each bit in A to the right B times and 0 is stored at MSB position           |
| TEST   | TEST A, B | Performs bit-wise AND operation and affects the flag register                       |
| XOR    | XOR A, B  | Performs a bitwise XOR operation (with A and B) and stores the result in A          |
