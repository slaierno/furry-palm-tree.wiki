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