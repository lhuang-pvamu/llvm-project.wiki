The matrix instruction extension is largely borrowed from [Gemmini Project](https://github.com/ucb-bar/gemmini) with mild revisions. The big difference is that our extension assumes a fixed size of matrix and vector product (MVP). The matrix size is fixed 128x128, and the vector size is 1x128. 'C = A * B' where C is <1 x 128>, A is an activation vector <1 x 128>, and B is a stationary weight matrix <128 x 128>. Moreover, we have the following assumption:

* SEW = 32b 

* 4 matrix registers: (ms0 - ms3)

* 32 vector registers: (vs0 - vs31)


Each MVP operation can consist of two consecutive instructions (preload followed by compute) or a combined instruction (preload and compute). 

Example: 

```
//// OS MVP example ////
// rd = OutputC (vector)
// rs1 = InputA (vector)
// ms0 = InputB (matrix)
// MVP OutputC = InputA * InputB 
// Two consecutive instructions
1. mvp.preload $rs1 $ms0
2. mvp.compute $rd

or a single instruction saving the result to $rd
1. mvp.compute $rs1 $ms0 $rd

```

1. Matrix and Vector Product (MVP):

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


