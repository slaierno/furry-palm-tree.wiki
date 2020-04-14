# Instruction set

1. [Notes](#notes)
1. [Assembly](#assembly)
   1. [Assembly Instructions Cheatsheet](#assembly-instructions-cheatsheet)
   1. [TRAPs](#traps)
   1. [Pseudo operations](#pseudo-operations)

## Notes
* `CC` stays for Condition Codes. There are three 1-bit Condition Codes, **n**egative, **z**ero and **p**ositive. Only one of them can be set at a given time.
* Instructions tagged with <sup>+</sup> modify the Condition Codes, which are checked by the `BR` operations
* Explicit numbers are always prefixed with `#` if decimal, `#x` if hexadecimal.
* `SE(X)` means *sign-extend X to 16 bit*, extending the MSB to preserve the sign to the "newly added" bits.
  * *Example:*<br>
    `0b10011` is sign-extended to `0b1111111111110011`, preserving its negative value -13.
  * In the description we always assume numbers to be sign-extended unless otherwise stated.
* `ZE(X)` means *zero-extend X to 16 bit*, adding just 0s to the "newly added" bits.
  * *Example:*<br>
    `0b10011` is zero-extended to `0b0000000000010011`, modifying its value from -13 to 19.
* `PC` is the Program Counter, the register where the current instruction address is stored. Sometimes the pseudo-code needs to explicitly refer to this.
* Only registers from `R0` to `R7` are addressable. Moreover, `R7` can be used or modified implicitly by `RET`, `TRAP`, `JSR` and `JSRR` and `R6` can be used and modified by `RTI`

## Assembly

### Assembly Instructions Cheatsheet

[comment]: # (Those &nbsp; are awful but they're the only way to avoid line wrapping of the code blocks)

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Instruction&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pseudocode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| ----------- | ---------- | ----------- |
| `ADD Rx Ry Rz`<sup>+</sup> | `Rx := Ry + Rz` | Sums `Ry` and `Rz` and stores the result into `Rx` |
| `ADD Rx Ry #imm5`<sup>+</sup> | `Rx := Ry + SE(imm5)` | Sums `Ry` and `imm5` and stores the result into `Rx` |
| `AND Rx Ry Rz`<sup>+</sup> | `Rx := Ry & Rz` | Does bitwise AND between `Ry` and `Rz` and stores the result into `Rx` |
| `AND Rx Ry #imm5`<sup>+</sup> | `Rx := Ry & SE(imm5)` | Does bitwise AND between `Ry` and `imm5` and stores the result into `Rx` |
| `XOR Rx Ry Rz`<sup>+</sup> | `Rx := Ry ^ Rz` | Does bitwise XOR between `Ry` and `Rz` and stores the result into `Rx` |
| `XOR Rx Ry #imm5`<sup>+</sup> | `Rx := Ry ^ SE(imm5)` | Does bitwise XOR between `Ry` and `imm5` and stores the result into `Rx` |
| `BR[nzp] LABEL` | `if(CC=[nzp]) goto LABEL` | Jumps to `LABEL` if one of the indicated CC is set to 1. Note that `BR` equals `BRnzp`.|
| `JMP Rx` | `goto Rx` | Jumps to the instruction at the address contained into `Rx`|
| `RET` | `goto R7` | Jumps to the instruction at the address contained into `R7`|
| `JSR LABEL` | `R7 := PC`<br>`goto LABEL` | Stores the PC into `R7` and jumps to `LABEL`|
| `JSRR Rx` | `R7 := PC`<br>`goto Rx` | Stores the PC into `R7` and jumps to the address contained into `Rx`|
| `LD Rx LABEL`<sup>+</sup> | `Rx := mem[LABEL]` | Loads into `Rx` the value stored at `LABEL` |
| `LDI Rx LABEL`<sup>+</sup> | `Rx := mem[mem[LABEL]]` | Loads into `Rx` the value at the address stored in `LABEL`|
| `LDR Rx Ry #off6`<sup>+</sup> | `Rx := mem[Rx + SE(off6)]` | Loads into `Rx` the value at the address `Rx + off6` |
| `LEA Rx LABEL`<sup>+</sup> | `Rx := LABEL` | Loads into `Rx` the the address of `LABEL` |
| `NOT Rx Ry`<sup>+</sup> | `Rx := ~Ry` | Does the bitwise NOT of `Ry` and stores it into `Rx` |
| `RTI` | _TODO_ | _TODO_ |
| `ST Rx LABEL` | `mem[LABEL] := Rx` | Stores `Rx` into the `LABEL` |
| `STI Rx LABEL` | `mem[mem[LABEL]] := Rx` | Store `Rx` at the address stored in `LABEL`|
| `STR Rx Ry #off6` | `mem[Rx + SE(off6)] := Rx` | Stores `Rx` at the address `Rx + off6` |
| ~~`TRAP #xtrapv8`~~* | ~~`R7 := PC`<br>`goto ZE(trapv8)`~~ | ~~Stores the PC into `R7` and jumps to the system call at the zero-extended address `trapv8`~~|
| `LSHF Rx Ry #imm4`<sup>+</sup> |  `Rx := Ry << imm4` | Does the left shift of `Ry` by `imm4` bits and stores it into `Rx`|
| `RSHFA Rx Ry #imm4`<sup>+</sup> |  `Rx := Ry >> imm4` | Does the arithmetic right shift of `Ry` by `imm4` bits and stores it into `Rx`|
| `RSHFL Rx Ry #imm4`<sup>+</sup> |  `Rx := Ry >>> imm4` | Does the logic right shift of `Ry` by `imm4` bits and stores it into `Rx`|

\*TRAP assembly is disabled in favour of using specific TRAP codes.

### TRAPs

Calling explicit TRAP instruction with `TRAP #xtrapv8` is forbidden by the project assembler. Specific TRAP instructions are given on its behalf. The assembler will take care of translating each specific TRAP instruction in the corresponding `TRAP #xtrapv8` and subsequently into machine code.

| TRAP call | Equivalent assembly |
| --------- | ------------------- |
| `GETC`    | `TRAP #x20`         |
| `OUT`     | `TRAP #x21`         |
| `PUTS`    | `TRAP #x22`         |
| `IN`      | `TRAP #x23`         |
| `PUTSP`   | `TRAP #x24`         |
| `HALT`    | `TRAP #x25`         |

### Pseudo operations

In order to make the developer life easier, some pseudo-operations are given.

| Pseudo-op | Description |
| --------- | ----------- |
| `.ORIG #xadd` | Tells where to start storing the object code. Usual value is `#x3000`, the user space starting address |
| `LABEL .FILL #val` | Place the value `val` at the address represented by `LABEL` |
| `LABEL .BLKW #cnt [#val]` | Reserve `cnt` memory locations for data the address represented by LABEL and optionally initialize every memory word with `#val`. |
| `LABEL .STRINGZ "<str>"` | Place a null-terminated string <str> starting at the address represented by LABEL |
| `NAME .ALIAS Rx` | _TODO_: Considers `NAME` as an alias for the register `Rx` |
| `.END` | Tells the assembler to stop assembling the code |