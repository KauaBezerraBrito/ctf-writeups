# where are the robots

- **Category:** Web Exploitation
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Find a hidden web page containing the flag by inspecting the website's robots.txt file.

## Approach

The challenge title suggested a reference to web crawlers.

I accessed the `/robots.txt` file through the browser and found a `Disallow` directive pointing to a hidden HTML page.

```text
User-agent: *
Disallow: /<hidden-page>.html
```

I then accessed the specified path directly through the browser, where the flag was displayed.

## Lessons Learned

- Understanding the purpose of the `robots.txt` file.
- Understanding the `User-agent` and `Disallow` directives.
- Discovering hidden web resources.
- Recognizing that `robots.txt` is not an access control mechanism.