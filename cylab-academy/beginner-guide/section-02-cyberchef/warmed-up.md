# Warmed Up

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Convert a hexadecimal number (base 16) to decimal (base 10).

## Approach

The given hexadecimal value was `0x3D`.

### Method 1: Direct Conversion

In hexadecimal, `D` represents the decimal value 13.

```text
3 × 16¹ + 13 × 16⁰
= 48 + 13
= 61
```

### Method 2: Binary Conversion

Each hexadecimal digit can be represented by four bits.

```text
3 = 0011
D = 1101

00111101
= 32 + 16 + 8 + 4 + 1
= 61
```

Both methods produced the same decimal value.

## Lessons Learned

- Understanding hexadecimal notation and the `0x` prefix.
- Converting hexadecimal numbers to decimal.
- Converting hexadecimal numbers to binary.
- Understanding positional numeral systems.