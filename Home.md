Welcome to the _Furry Palm Tree_ wiki!

# What is Furry Palm Tree?

_Furry Palm Tree_ (FPT) is a fictional computer based on the well known [LC-3b computer](https://justinmeiners.github.io/lc3-vm/supplies/lc3-isa.pdf). 

Its goal is to extend that architecture to create a fictional gaming computer to develop on for educational purpose. Having such hardware limitations and being forced to use a RISC assembly will be a challenge even for experienced developers.

Its secondary goal is to keep myself trained in some C++ developing. Any suggestion in that regard is very much apprecciated, since I'm no C++ expert.

## FPT features

* A fully functional Virtual Machine (VM), inspired by [justinmeiners tutorial](https://justinmeiners.github.io/lc3-vm/). You can clearly see around some traces of his code
* An extension to the ISA, using the `RES` instruction to implement bit shift logic and the `NOT` opcode to implement a `XOR` operation, as in [this LC-3b revision](https://courses.engr.illinois.edu/ece411/sp2019/mp/LC3b_ISA.pdf). This introduce four new assembly instructions: `XOR`, `LSHF`, `RSHFA` and `RSHFL`. The other instructions are left as in the LC-3a version, and the addressing remains 16-bit based.
  * Note that the aforementioned modifcations keep this VM fully backward-compatible with the LC-3a.
* A video hardware simulator (WIP), which takes full advantage of the new shift operations since 8 bit are used for each pixel representeion. A sprite engine is planned too.
* An assembler (WIP) which will features some additional pseudo operations like `.ALIAS`