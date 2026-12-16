# PW Crack 2

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** Beginner picoMini 2022
- **Status:** Solved

## Objective

Recover a password represented by hexadecimal character codes in a Python script to decrypt the flag.

## Approach

After downloading the provided files, I inspected the Python script:

```bash
cat level2.py
```

While analyzing the password validation function, I noticed that the expected password was constructed using the `chr()` function with hexadecimal values.

I consulted an ASCII table to convert each hexadecimal value into its corresponding character and reconstructed the password.

Then, I executed the script:

```bash
python3 level2.py
```

After entering the recovered password, the program decrypted the flag using XOR and displayed it.

## Lessons Learned

- Understanding hexadecimal representation.
- Interpreting ASCII character codes.
- Understanding Python's `chr()` function.
- Recognizing that simple obfuscation does not provide
  effective protection for hardcoded credentials.

## References

- [ASCII Table](https://www.ascii-code.com/pt)