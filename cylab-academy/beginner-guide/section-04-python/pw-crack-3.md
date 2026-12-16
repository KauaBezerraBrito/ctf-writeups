# PW Crack 3

- **Category:** General Skills
- **Difficulty:** Medium
- **Source:** Beginner picoMini 2022
- **Status:** Solved

## Objective

Identify the correct password from a list of seven candidates by comparing their MD5 hashes with the hash provided.

## Approach

After downloading the provided files, I inspected the Python script:

```bash
cat level3.py
```

The script used the `hashlib` library to calculate MD5 hashes and compare them with the hash stored in the `level3.hash.bin` file.

I also identified a list containing seven possible passwords.

Instead of testing each password manually, I modified the password validation function to automatically iterate over the provided list.

```python
def level_3_pw_check(pw_list):
    for pw in pw_list:
        user_pw_hash = hash_pw(pw)

        if user_pw_hash == correct_pw_hash:
            print("Welcome back... your flag, user:")
            decryption = str_xor(flag_enc.decode(), pw)
            print(decryption)
            return
```

I moved the function call below the password list and passed the list as an argument:

```python
level_3_pw_check(pos_pw_list)
```

Then, I executed the modified script:

```bash
python3 level3.py
```

When a matching hash was found, the program used the corresponding password to decrypt the flag using XOR.

## Lessons Learned

- Understanding password hashing and MD5.
- Working with the Python `hashlib` library.
- Understanding the difference between hashing and encryption.
- Automating password testing using a predefined list.
- Modifying existing Python scripts to automate tasks.