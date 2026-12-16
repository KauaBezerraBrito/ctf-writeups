# Super SSH

- **Category:** General Skills
- **Difficulty:** Easy
- **Source:** picoCTF 2024
- **Status:** Solved

## Objective

Establish a secure connection to a remote server using SSH.

## Approach

I checked the usage information for the `ssh` command and identified the options required to specify the remote host, port, and username.

```bash
ssh -p PORT -l USERNAME HOST
```

After authenticating with the password provided by the challenge, the server returned the flag and closed the connection.

## Lessons Learned

- Establishing remote connections using SSH.
- Specifying a port using the `-p` option.
- Specifying a username using the `-l` option.
- Authenticating with a password.