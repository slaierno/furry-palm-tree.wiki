# Things to be done

## Wiki

- [ ] Add a wiki page for machine code
- [ ] Add a wiki page for how the assembler works
- [ ] Update the wiki with some tutorials
  - [x] ~~How to make a `XOR`~~
  - [x] How to make a `OR`
  - [x] How to make a `NEG`
  - [x] How to make a `SUB`
  - [x] How to multiply
    - [x] Multiply using _shift and addition_
    - [x] Check if it works
  - [x] How to divide
    - [x] Divide using _long division_
    - [x] Check if it works
    - [ ] Optimize it?

## Code

- [ ] Complete the assembler
   - [x] Validate labels inline with instructions
   - [ ] Parse labels inline with instructions
   - [x] Allow forward-declared labels
   - [ ] Add the `.ALIAS` pseudo-op
- [ ] Complete and test the video hardware
- [ ] Test different build target, at least Linux, Windows and Android
- [ ] Think about input. Keyboard is ok, but maybe a controller...?
- [ ] Interrupts


# Future improvements

- [ ] The design should be updated with hardware details
  - [ ] How many cycle does an operation take?
  - [ ] How many components should we add? Is a DMAC reasonable?
  - [ ] What the CPU and memory clock are?
- [ ] The VM should become an emulator. Design a clock-accurate main cycle
- [ ] Decide whether to add custom operation or let the compiler expand them
- [ ] Add a `SUB Rx Ry Rz` operation. This could be achieved via setting bit 3 or 4 to 1 or letting the assembler translate it to:
  ````
  NOT Rx Ry
  ADD Rx Rx #1
  ADD Rx Rx Rz
  ````
- [ ] Add a `SUB Rx Ry #imm5` operation. This could be achieved through the assembler translating it into `ADD Rx Ry #-imm5`
- [ ] Add `INC Rx` and `DEC Rx` operation. These are just aliases for `ADD Rx Rx #1` and `ADD Rx Rx #-1`
- [x] Add a `XOR Rx Ry Rz` and a `XOR Rx Ry #imm5` operation. The `NOT Rx Ry` operation can be interpreted as a `XOR Rx Ry #x1F`
   - [x] Add VM support
   - [x] Add assembly support