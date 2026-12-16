# Bases

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Decode a Base64-encoded message.

## Approach

I used [CyberChef](https://gchq.github.io/CyberChef/) to decode the provided string.

I entered the string into the input field and selected the `From Base64` operation.

The decoded output revealed the content required for the flag.

## Lessons Learned

- Using CyberChef for data decoding.
- Understanding Base64 encoding.
- Understanding the difference between encoding and encryption.