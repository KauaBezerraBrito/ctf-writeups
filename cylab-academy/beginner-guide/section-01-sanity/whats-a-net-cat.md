# what's a net cat?

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Establish a connection to a remote server using Netcat.

## Approach

I consulted the Netcat manual to understand how to use the `nc` command:

```bash
man nc
```

Then, I connected to the remote server using the provided hostname and port:

```bash
nc HOST PORT
```

The server returned the flag directly through the established connection.

## Lessons Learned

- Consulting command documentation using `man`.
- Establishing TCP connections using Netcat.
- Receiving data from a remote server.