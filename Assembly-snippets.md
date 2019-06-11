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
