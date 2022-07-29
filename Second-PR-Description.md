## File structure

SIMD instructions have been implemented in files under `plugins/arm/semantics` with the `aarch64-simd-` prefix,
in the `aarch64` package. This is done as  `bap` only looks in the top level of the `semantics` folder,
so adding a subdirectory `simd` won't be recognised.
For FP instructions soon to be implemented, this approach (with prefix `aarch64-fp`) will also be used.

## `nth-reg-in-group` primitive
For instructions in the `CASP` and `LDn` families, LLVM gives BAP register groups like `X0_X1` or `Q0_Q1_Q2` which used to require a large switch statement like the following to extract the actual register:
```lisp
(defun first-reg-in-group (r-pair)
  (case (symbol r-pair)
    'X0_X1 X0
    'X1_X2 X1
    ;; ...
    'X30_X31 X30))
```

A new Primus Lisp primitive, `(nth-reg-in-group sym n)`, returns the `n`th register in a register group passed in as a symbol, `sym`.
For example, `(nth-reg-in-group 'D0_D1_D2_D3 2)` returns `D2`.
(:warning: there is a slight problem with the implementation, please see the notes on `CASP` below)

## Instructions

There are a lot of instructions implemented in this PR; these are sufficient to **fully lift** the [cntlm](http://cntlm.sourceforge.net/) binary (cross-compiled for aarch64), tested using the `--print-missing` option to `bap disassemble`.

Instructions added are listed here, with some containing the BIL code hidden under a collapsible menu.

### Arithmetic
<details>
<summary> <code>ADDS*ri</code>, <code>ADDS*rs</code>, <code>ADD*rx</code>, <code>ADDXrx64</code> </summary>

```
Instruction: adds x0, x1, x2
Opcode: 20 00 02 ab
{
  #3 := R2 + R1
  NF := 63:63[#3]
  VF := 63:63[R1] & 63:63[R2] & ~63:63[#3] | ~63:63[R1] & ~63:63[R2] &
    63:63[#3]
  ZF := #3 = 0
  CF := 63:63[R1] & 63:63[R2] | 63:63[R2] & ~63:63[#3] | 63:63[R1] &
    ~63:63[#3]
  R0 := #3
}
```
</details>

<details>
<summary> <code>SUBXr*</code>, <code>SUBSXrx</code>, <code>SUBSXrx64</code> </summary>

Similar to `ADDS`.
</details>

<details>
<summary> <code>UMADDLrr</code>, <code>SMADDLrr</code>, <code>UMSUBLrr</code>, <code>SMSUBLrr</code> </summary>

```
Instruction: umaddl x0, w1, w2, x3
Opcode: 20 0c a2 9b
{
  R0 := R3 + extend:64[31:0[R1] * 31:0[R2]]
}
```
The rest are similar.
</details>

<details>
<summary> <code>UMULHrr</code> </summary>

```
Instruction: umulh x0, x1, x2
Opcode: 20 7c c2 9b
{
  R0 := high:64[pad:128[R1] * pad:128[R2]]
}
```
</details>

<details>
<summary> <code>ADR</code> </summary>

```
Instruction: adr x0, 0xABCD
Opcode: 60 5e 05 30
{
  mem := mem with [R0, el]:u64 <- 0xABCD
}
```
</details>

### Atomic
<details>
<summary> <code>CASP</code> family :warning: </summary>

This uses the `load-acquire` and `store-release` intrinsics as described in #1458.

```
Instruction: caspal x0, x1, x2, x3, [x4]
Opcode: 82 fc 60 48
{
  #0 := mem[R4, el]:u128
  #1 := low:64[#0]
  #2 := high:64[#0]
  call(intrinsic:load-acquire)
  #4 := #0 = (R1.R0)
  if (#4) {
    call(intrinsic:store-release)
    mem := mem with [R4, el]:u128 <- R3.R2
  }
  R0 := #1
  R1 := #2
}
```

(:warning:)
The `nth-reg-in-group` primitive is also used to extract the registers in the `xa_xb` pairs.
However, its implementation prevents the following expression from reifying correctly:
```lisp
(concat
  (nth-reg-in-group 'X0_X1 0)
  (nth-reg-in-group 'X0_X1 1))
```
The expected result is `X0.X1`, but printing out the result with `msg` gives `0x30000000000000004`.
As a temporary workaround, a helper function `(register-pair-concat r-pair)` has been defined, containing a large switch statement with cases for each `'Xa_Xb`, but this is not ideal.
Some advice on how to resolve this would be much appreciated.

</details>

### Data movement
BIL code has not been provided for most instructions in this category due to the amount of instructions and the minute differences between them.

Loads:
- `LDR*ro*`, `LDR*pre`, `LDR*post`, `LDR*ui`
- `LDRBBro*`, `LDRBBpre`, `LDRBBpost`
- `LDRHHro*`, `LDRHHpre`, `LDRHHpost`, `LDRHHui`
- rest of `LDP*pre` and `LDP*post`, `LDP*i`
- `LDRSWui`, `LDRSWro*`
- `LDURBBi`, `LDURHHi`
- `LDURSB*i`, `LDURSH*i`, `LDURSWi`
- `LDUR*i`

Stores:
- `STR*ro*`, `STR*pre`, `STR*post`
- `STRHHui`
- `STRBBro*`, `STRBBpre`, `STRBBpost`
- `STP*pre`, `STP*post`, `STP*i`
- `STURHHi`, `STURBBi`

Other:
<details>
<summary> <code>EXTR*rri</code> </summary>

```
Instruction: extr x0, x1, x2, #5
Opcode: 20 14 c2 93
{
  R0 := 68:5[R1.R2]
}
```
</details>

### Logical

<details>
<summary> <code>ANDS*ri</code>, <code>ANDS*rs</code> </summary>

```
Instruction: ands x0, x1, x2, LSL #2
Opcode: 20 08 02 ea
{
  #3 := R2 << 2
  #4 := R1 & #3
  NF := 63:63[#4]
  ZF := #4 = 0
  CF := 0
  VF := 0
  R0 := #4
}
```
</details>

<details>
<summary> <code>BIC*r</code>, <code>BICS*rs</code> </summary>

```
Instruction: bic x0, x1, x2, asr #4
Opcode: 20 10 a2 8a
{
  #3 := R2 ~>> 4
  #4 := ~#3
  R0 := R1 & #4
}
```
</details>

<details>
<summary> <code>REV*r</code>, <code>REV16*r</code>, <code>REV32Xr</code> </summary>

Note that `REV16*r` etc. reverses the bytes within each container of size 16.
```
Instruction: rev x0, x1
Opcode: 20 0c c0 da
{
  R0 :=
    7:0[R1].15:8[R1].23:16[R1].31:24[R1].39:32[R1].47:40[R1].55:48[R1].63:56[R1]
}
```
```
Instruction: rev16 w0, w1
Opcode: 20 04 c0 5a
{
  R0 := high:32[R0].23:16[R1].31:24[R1].7:0[R1].15:8[R1]
}
```
</details>

<details>
<summary> <code>ASRV*r</code>, <code>LSRV*r</code>, <code>LSLV*r</code>, <code>RORV*r</code>, <code>RBIT*r</code> </summary>

Nothing special about these.
</details>

### Special
- `BRK` which passes the label argument to a `intrinsic:software-breakpoint` call

### SIMD
We use `.` to indicate one of `B`, `H`, `S`, `D`, `Q` instead of `*` to avoid name conflicts with existing non-SIMD macros.

- `LD` for single and multiple structures
- `LDR.ui`, `LDR.roX`, `LDP.i`, `LDUR.i`
- elementwise `ADD`, `SUB`, `MUL`, `AND`, `EOR`, `NOT`, `ORR`, `ORN`
- `INSvi32gpr`, `INSvi32lane`
- some vector `MOVI` variants
- `EXTv16i8`, `EXTv8i8`
