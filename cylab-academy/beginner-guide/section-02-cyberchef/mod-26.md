# Mod 26

- **Category:** Cryptography
- **Difficulty:** Easy
- **Source:** picoCTF 2021
- **Status:** Solved

## Objective

Decrypt a message encrypted using ROT13.

## Approach

I downloaded the provided file using `wget`:

```bash
wget URL
```

Then, I displayed its contents:

```bash
cat values.txt
```

I researched ROT13 and learned that it is a substitution cipher that shifts each letter by 13 positions in the alphabet.

I used [rot13.com](https://rot13.com/) to decrypt the message and retrieve the flag.

## Lessons Learned

- Downloading files using `wget`.
- Understanding how the ROT13 substitution cipher works.
- Understanding that applying ROT13 twice restores the original message.

## References

- [ROT13 - Wikipedia](https://en.wikipedia.org/wiki/ROT13)