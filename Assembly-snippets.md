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

# Long division

This should still be tested

```
;Performs R0:=R1/R2 and R1:=R1%R2
;If R2=0, set R0:=0xFFFF and return
;Does it work with negatives?
;Consumes both R1 and R2
;Uses R3 and R4
DIV
  AND R0 R0 & 0
  ADD R2 R2 #0
  BRz ERROR
  NOT R3 R2
  ADD R3 R3 #1
  SHIFT
    LSHF R3 R3 #1
    ADD R4 R1 R3
    BRp SHIFT
    BRz FOUND
    RSHFA R3 R3 1
    NEXT
      LSHF R0 R0 #1
      ADD R4 R1 R3
      BRn SKIP
      FOUND
        ADD R0 R0 1
        ADD R1 R4 0
        SKIP
        ADD R4 R3 R2
        BRz DONE
        RSHFA R3 R3 #1
        BR NEXT
  ERROR
  ADD R0 R2 #-1
  DONE
```