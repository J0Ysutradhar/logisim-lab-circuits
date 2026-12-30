# Logisim Lab Equations

Equations for building circuits in Logisim using only **AND, OR, and NOT** gates.

## 1. BCD to 7-Segment Display

Input: `D C B A` where **D is MSB** and **A is LSB**. Output: segments `a b c d e f g`.

| Digit | D | C | B | A | Segments ON |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | a b c d e f |
| 1 | 0 | 0 | 0 | 1 | b c |
| 2 | 0 | 0 | 1 | 0 | a b g e d |
| 3 | 0 | 0 | 1 | 1 | a b g c d |
| 4 | 0 | 1 | 0 | 0 | f g b c |
| 5 | 0 | 1 | 0 | 1 | a f g c d |
| 6 | 0 | 1 | 1 | 0 | a f g e c d |
| 7 | 0 | 1 | 1 | 1 | a b c |
| 8 | 1 | 0 | 0 | 0 | a b c d e f g |
| 9 | 1 | 0 | 0 | 1 | a b c d f g |

### Equations

```text
a = D + B + CA + C'A'
b = C' + BA + B'A'
c = C + B' + A
d = D + C'B + C'A' + BA' + CB'A
e = C'A' + BA'
f = D + CB' + CA' + B'A'
g = D + C'B + CB' + BA'
```

Segment positions: `a` top, `b` top-right, `c` bottom-right, `d` bottom, `e` bottom-left, `f` top-left, `g` middle.

Logisim 7-Segment Display pin order:

- Top pins, left to right: `g f a b`
- Bottom pins, left to right: `e d c decimal point`
- Connect decimal point to Ground or Constant 0.

Build order: input pins D C B A, NOT gates for D' C' B' A', vertical buses, one segment block at a time, AND gates for product terms, OR gate for the sum, then connect to the display.

Test: `0000` shows 0, `0001` shows 1, `0101` shows 5, `1001` shows 9.

Note: inputs `1010` to `1111` are don't cares because BCD digits end at 9.

## 2. Full Adder

Input: `A`, `B`, `Cin`. Output: `Sum`, `Cout`.

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Equations

```text
Sum  = A'B'Cin + A'BCin' + AB'Cin' + ABCin
Cout = AB + ACin + BCin
```

Short form with XOR: `Sum = A xor B xor Cin`, `Cout = AB + Cin(A xor B)`.

Build order: input pins A B Cin, NOT gates for A' B' Cin', four 3-input AND gates into a 4-input OR gate for Sum, three 2-input AND gates into a 3-input OR gate for Cout, output pins Sum and Cout.

Memory rule: Sum is 1 when one or three inputs are 1. Cout is 1 when two or three inputs are 1.

## 3. Multiplexer

### 4-to-1 Multiplexer

Data input: `I0 I1 I2 I3`. Select line: `S1 S0`. Output: `Y`.

| S1 | S0 | Y |
|---|---|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

### Equation

```text
Y = S1'S0'I0 + S1'S0I1 + S1S0'I2 + S1S0I3
```

Build order: input pins I0 I1 I2 I3 S1 S0, NOT gates for S1' and S0', four 3-input AND gates, one 4-input OR gate, output pin Y.

### 2-to-1 Multiplexer

```text
Y = S'I0 + SI1
```

S = 0 gives Y = I0. S = 1 gives Y = I1.

A multiplexer is a data selector: the select lines choose which input goes to the output.
