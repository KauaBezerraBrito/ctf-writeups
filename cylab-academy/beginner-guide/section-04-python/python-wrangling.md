# Python Wrangling

- **Category:** General Skills
- **Difficulty:** Medium
- **Source:** picoCTF 2021
- **Status:** Solved

## Objective

Recover the flag by decrypting an encrypted file using a provided Python script and password.

## Approach

After downloading the provided files, I inspected the Python script to understand how it handled command-line arguments and encryption.

I also checked the available command-line options:

```bash
python3 ende.py -h
```

The script uses the Fernet implementation from the `cryptography` library and accepts the `-d` option for decryption.

I retrieved the provided password:

```bash
cat password.txt
```

Then, I executed the script in decryption mode:

```bash
python3 ende.py -d flag.txt.en
```

After entering the correct password, the script successfully decrypted the file and displayed the flag.

## Lessons Learned

- Executing Python scripts with command-line arguments.
- Understanding argument handling through `sys.argv`.
- Understanding basic symmetric encryption with Fernet.
- Using command-line help options to understand program usage.