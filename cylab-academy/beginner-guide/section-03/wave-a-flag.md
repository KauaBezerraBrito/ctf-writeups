# Wave a flag

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2021
- **Status:** Solved

## Objective

Retrieve a flag from the provided executable file.

## Approach

I downloaded the executable using `wget`:

```bash
wget URL
```

### Method 1: Using cat

```bash
cat warm
```

Although the output contained non-printable characters, the flag was visible in plaintext.

### Method 2: Using strings

```bash
strings warm
```

The command extracts printable character sequences from binary files, providing a cleaner and more readable output.

### Method 3: Using Command-Line Arguments

I granted execution permission to the file:

```bash
chmod +x warm
```

Then, I executed the program:

```bash
./warm
```

The program suggested using the `-h` option.

```bash
./warm -h
```

The program displayed the flag.

## Lessons Learned

- Understanding the difference between text and binary files.
- Extracting printable character sequences using `strings`.
- Identifying sensitive information embedded in executables.
- Managing file execution permissions using `chmod`.
- Executing programs from the current directory.
- Passing command-line arguments to a program.