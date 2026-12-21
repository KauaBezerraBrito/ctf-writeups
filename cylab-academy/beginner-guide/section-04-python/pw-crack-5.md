# PW Crack 5

- **Category:** General Skills
- **Difficulty:** Medium
- **Source:** Beginner picoMini 2022
- **Status:** Solved

## Objective

Recover the flag by identifying the correct password from an external dictionary using the provided Python password checker.

## Approach

After reviewing `level5.py`, I identified that the password verification and flag decryption mechanisms were the same as in PW Crack 3 and PW Crack 4.

However, instead of providing password candidates directly in the source code, this challenge provided an external file named `dictionary.txt`.

I researched how to read a text file into a Python list and used a list comprehension combined with the `strip()` method to extract the password candidates.

```python
dictionary = open('dictionary.txt', 'r')
pw_list = [line.strip() for line in dictionary]
level_5_pw_check(pw_list)
```

I reused the password verification logic from the previous challenges, comparing each candidate's MD5 hash against the provided hash.

When a matching hash was found, the original XOR-based decryption function recovered the flag.

## Lessons Learned

- Understanding how dictionary attacks work.
- Performing offline password cracking in an authorized environment.
- Reading text files in Python.
- Using list comprehensions to construct lists.
- Removing newline characters before hashing strings.
- Reusing existing logic with different input sources.

## References

- [GeeksforGeeks — Read Text File Into List in Python](https://www.geeksforgeeks.org/python/python-read-text-file-into-list-or-array/)
