# PW Crack 1

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** Beginner picoMini 2022
- **Status:** Solved

## Objective

Identify the password required to decrypt the flag by analyzing the provided Python script.

## Approach

After downloading the provided files, I inspected the Python script:

```bash
cat level1.py
```

While analyzing the password validation function, I noticed that the expected password was hardcoded in a conditional statement.

I then executed the script:

```bash
python3 level1.py
```

After entering the password found in the source code, the program decrypted the flag using XOR and displayed it.

## Lessons Learned

- Analyzing Python source code.
- Identifying hardcoded credentials.
- Understanding basic password validation logic.
- Understanding the security risks of storing plaintext passwords in source code.