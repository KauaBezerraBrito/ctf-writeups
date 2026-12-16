# Tab, Tab, Attack

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2021
- **Status:** Solved

## Objective

Navigate through nested directories and retrieve the flag from the provided executable.

## Approach

I downloaded and extracted the provided ZIP archive:

```bash
wget URL
unzip Addadshashanammu.zip
```

Then, I navigated through the nested directories using `cd` until I reached the executable and its C source file.

### Method 1: Inspecting the Binary

```bash
cat fang-of-haynekhtnamet
```

The flag was visible among the readable characters.

### Method 2: Inspecting the Source Code

```bash
cat fang-of-haynekhtnamet.c
```

The source code contained the flag in plaintext within a `printf` statement.

### Method 3: Extracting Printable Strings

```bash
strings fang-of-haynekhtnamet
```

The command extracted printable character sequences from the executable, including the flag.

### Method 4: Executing the Program

```bash
./fang-of-haynekhtnamet
```

The program displayed the flag directly.

## Lessons Learned

- Extracting ZIP archives using `unzip`.
- Navigating nested directories.
- Inspecting source code and binary files.
- Extracting printable character sequences using `strings`.
- Executing programs from the current directory.