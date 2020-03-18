# Basic arithmetical operations

## Negative number
```
;Performs R0:=-R1
NOT R0 R1
ADD R0 R0 #1
```

## Subtraction
```
;Performs R0:=R1-R2
NOT R0 R2
ADD R0 R0 #1
ADD R0 R0 R1
```

## Bitwise OR
```
;Performs R0:=R1^R2
AND R0 R1 R2
XOR R0 R0 R1
XOR R0 R0 R2
```
The OR is quite an interesting operation. If we do not want to store the result but just to perform a logical-OR-based branch, this could be achieved by testing the XOR and _then_ the AND only if the XOR fails. In other words, if we do not use R0, this code:

```
AND R0 R1 R2
XOR R0 R0 R1
XOR R0 R0 R2
BRnp LABEL
```

Is functionally identical to this

```
XOR R0 R1 R2
BRnp LABEL
AND R0 R1 R2
BRnp LABEL
```

Another thing to be considered is that we can use this method to store _logical_ OR (not bitwise!):

```
XOR R0 R1 R2
BRnp DONE
AND R0 R1 R2
DONE
```

At the `DONE` position, we will have into `R0` a non-zero value if one between R1 and R2 is non-zero. The explanation is quite simple.
 - `XOR R0 R1 R2` can result to 0 if and only if `R1` and `R2` hold the same value. 
    - If they were different, they could have not been both 0 (otherwise, the would have been _equal_, which is the opposite of _different_). Therefore, R0 now holds a non-zero value and `BRnp DONE` will skip to done with a logical _TRUE_ into `R0`.
    - If they are equal, though, we go to the next instruction...
 - Now, if `R1` and `R2` are equal, remember that doing the and between the same value just returns the value itself. Which is also the logical OR between a value and itself (remember that _A AND A = A_ and _A OR A = A_). Incidentally, this is _also_ the bitwise OR, but don't rely on that, because if we skipped after the `XOR`, `R0` _will *not*_ hold the bitwise OR.
# Shift and add multiplication

```
;Performs R0:=R1*R2
;No overflow managed
;Works with negative numbers
;Consumes both R1 and R2
;Uses R3
MUL
  AND R0 R0 #0
  ADD R2 R2 #0
  LOOP
    BRz DONE
    AND R3 R2 #x1
    BRz SKIP
      ADD R0 R0 R1
    SKIP
    LSHF R1 R1 #1
    RSHFL R2 R2 #1
    BR LOOP
  DONE
```

# Addition with overflow

TODO: TEST THIS

While this computer does not have support for overflow, it is quite easy to check if that happens after an `ADD` instruction.

## Store overflow state into CC

```
;Performs R0:=R1+R2, CC:=n if ADD overflowed
;Uses R3
;4-5 instruction per addition
ADD R0 R1 R2 ;R0:=R1+R2
XOR R3 R1 R2 ;MSB of R1^R2 is 1 if R1 and R2 have opposite sign
             ;In this case, overflow can not happen
BRn NEG_XOR
XOR R3 R0 R1 ;MSB of R0^R1 is 0 if R0 and R1 have the same sign
             ;In this case, overflow did not happen
BR  DONE
NEG_XOR
NEG R3 R3    ;We negate R3 so that we have CC=[zp] when overflow
             ;did not happen
DONE

;Equivalent version, different branch order
ADD R0 R1 R2 ;R0:=R1+R2
XOR R3 R1 R2 ;MSB of R1^R2 is 1 if R1 and R2 have opposite sign
             ;In this case, overflow can not happen
BRzp CHECK_OVF
NEG R3 R3    ;We negate R3 so that we have CC=[zp] when overflow
             ;did not happen
BR DONE
CHECK_OVF
XOR R3 R0 R1 ;MSB of R0^R1 is 0 if R0 and R1 have the same sign
             ;In this case, overflow did not happen
DONE
```

# Long division

Long binary division is the binary version of the decimal pen-and-paper long division. Let's try to do _147/13_ in binary (_0b1001011/0b1101_):
```
10010011|1101
```
We shift left the divisor as much as possible keeping it lower than the dividend (we mark with an underscore `_` the trailing 0s):
```
10010011|1101
 1101___|
```
We can then subtract the shifted divisor from the dividend, which will give us a *remainder*. Every time we perform a subtraction, we add 1 to the quotient (underneath the divisor):
```
10010011|1101
 1101___|
--------+----
  101011|1
```
If the shifted divisor is greater than the remainder, we shift it right until it becames again lower than the remainder. Every time we perform a right shift, we perform a right shift (or add a trailing 0) to the quotient (every divisor left-shift is indicated with a `>`).
```
10010011|1101
 1101___|
--------+----
  101011|1
 >>1101_|100
```
In this example we need to subtract again the shifted divisor from the remainder, adding 1 to the quotient:
```
10010011|1101
 1101___|
--------+----
  101011|1
 >>1101_|100
  ------+----
   10001|101
```
And then again, another left-shift to the divisor and another subtraction:
```
10010011|1101
 1101___|
--------+----
  101011|1
 >>1101_|100
  ------+----
   10001|101
   >1101|1010
   -----+----
     100|1011
```
We can stop when the remainder is lower than the divisor or, equivalently, if the shifted divisor is equal to the divisor.

The assembly code is the following:

```
;Performs R0:=R1/R2 and R1:=R1%R2
;If R2=0, set R0:=0xFFFF and return
;Does it work with negatives?
;Consumes both R1 and R2
;Uses R3 and R4
DIV
  AND R0 R0 #0
  NOT R3 R2
  ADD R3 R3 #1 ;R3 is now -R2, 
               ;this because we do not have a SUB operation, 
               ;so we shift the negative divisor left and 
               ;right and add it instead of subtracting it
  BRz ERROR ;We cannot divide by 0. Note that (~0+1)==0
  SHIFT ;We shift the divisor up to the highest lower-than-dividend value
        ;Remember that R3 is the -R2 and every subtraction is an ADD
    LSHF R3 R3 #1
    ADD R4 R1 R3
    BRp SHIFT
    BRz FOUND ;If we are lucky, we do not need to shift back because
              ;the shift divisor is exactly the dividend.
              ;We can also skip a some instructions, because
              ;R4 already holds R1+R3
    RSHFA R3 R3 #1 ;Shift back right because we shifted R3 until it
                   ;was greater than R1 to check if it was the last
                   ;possible shift
  NEXT
    LSHF R0 R0 #1  ;Shift left the quotient. At the first cycle it shifts a 0, so it's non-effective
    ADD R4 R1 R3   ;If the shifted divisor is greater than the dividend/remainder...
    BRn SKIP       ;..don't add 1 to the quotient and don't update the remainder
  FOUND
    ADD R0 R0 #1   ;Add 1 to the quotient
    ADD R1 R4 #0   ;Update the dividend/remainder with the subtraction result
  SKIP ;can this skip be moved below "BRz DONE"?
    ADD R4 R3 R2   ;If the shifted divisor is equal to the divisor itself...
    BRz DONE       ;We are done, R0 is the quotient and R1 is the remainder
    RSHFA R3 R3 #1 ;Otherwise, begin shifting right R3...
    BR NEXT        ;...(we will shift left the quotient after the branch)
  ERROR
  ADD R0 R2 #-1    ;return -1 in case of error...?
  DONE
```

TODOs and improvements:
 - [ ] Provide a version which handle negative dividend/divisor
 - [ ] Check if the `SKIP` label can be moved further down
 - [ ] If _R1/R2_ is a power of 2, we can make some optimisation, but that would slow down the overall process if it's _not_ a power of 2. Should we provide something?