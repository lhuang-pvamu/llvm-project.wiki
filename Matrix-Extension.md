1. Matrix Multiplication:

```
31:25 = func7
24:20 = rs2
19:15 = rs1
14 = rd valid?
13 = rs1 valid?
12 = rs2 valid?
11:7 = rd
6:0 = opcode
 
func7 =
              0x3 = All-In-One (load from rs1, compute on that data, store result to rs2)
              0x4 = Set matrix (load from rs1, set matrix)
 
opcode = 0001011
```

`Test `
