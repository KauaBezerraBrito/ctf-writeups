# 2warm

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Convert a decimal number (base 10) to binary (base 2).

## Approach

The given decimal value was `42`.

```text
42 = 32 + 8 + 2
   = 2⁵ + 2³ + 2¹
```

Therefore, its binary representation is:

```text
101010
```

## Lessons Learned

- Converting decimal numbers to binary.
- Understanding binary positional notation and powers of two.