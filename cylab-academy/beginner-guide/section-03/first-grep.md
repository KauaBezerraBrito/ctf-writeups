# First Grep

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Find a flag hidden inside a large text file without manually reading its entire contents.

## Approach

After downloading the provided file, I used the `grep` command to search for the known flag prefix.

```bash
grep "academy" file
```

The command returned the line containing the flag, allowing me to identify it without inspecting the entire file manually.

## Lessons Learned

- Searching for specific patterns using `grep`.
- Efficiently filtering large amounts of text.
- Using known flag formats to simplify searches.