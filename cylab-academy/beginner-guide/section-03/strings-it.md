# strings it

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Retrieve the flag from a binary file without executing it.

## Approach

I consulted the help information for the `strings` command:

```bash
strings -h
```

Then, I extracted printable character sequences from the file and filtered the output using `grep`:

```bash
strings -a strings.1 | grep "academy"
```

The `-a` option scans the entire file, while the pipe (`|`) redirects the output of `strings` to the input of `grep`.

The `grep` command filters the lines containing the specified pattern, revealing the flag.

## Lessons Learned

- Extracting printable character sequences from binary files.
- Filtering text using `grep`.
- Combining commands using pipes.
- Inspecting binary files without executing them.