# PW Crack 4

- **Category:** General Skills
- **Difficulty:** Medium
- **Source:** Beginner picoMini 2022
- **Status:** Solved

## Objective

Recover the flag using the Python password checker provided with the challenge.

## Approach

In PW Crack 3, I had already adapted the checker to work with a list instead of a single input. When I reviewed `level4.py`, I found that the list had grown from 7 entries to 100, but the verification logic was the same.

I reused that approach and left the original hashing and decryption functions unchanged. The script used an MD5 hash to verify the password and a separate function to decrypt the flag.

I kept the failure message outside the loop. A `break` would have exited only the loop, so the script would still have printed the failure message after a successful check. Using `return` exited the function instead.

The script displayed the flag, and CyLab Security Academy accepted my submission.

## Lessons Learned

- Reusing the same logic across challenges with different input sizes.
- Distinguishing password verification from file decryption.
- Understanding how `return` and `break` affect control flow in Python.