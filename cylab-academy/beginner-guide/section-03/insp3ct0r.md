# Insp3ct0r

- **Category:** Web Exploitation
- **Difficulty:** Easy
- **Source:** picoCTF 2019
- **Status:** Solved

## Objective

Inspect a website's client-side code to retrieve the flag.

## Approach

I accessed the provided website and opened the browser's Developer Tools.

I inspected three different components of the website:

- **HTML:** Using the Inspector, I found the first part of the flag inside an HTML comment.
- **CSS:** Using the Style Editor, I found the second part of the flag inside a comment in `mycss.css`.
- **JavaScript:** Using the Debugger, I found the third part of the flag inside a comment in `myjs.js`.

Finally, I combined the three parts in the correct order to reconstruct the complete flag.

## Lessons Learned

- Using browser Developer Tools.
- Inspecting HTML, CSS, and JavaScript files.
- Identifying information embedded in source code comments.
- Understanding why sensitive information should not be stored in client-side code.