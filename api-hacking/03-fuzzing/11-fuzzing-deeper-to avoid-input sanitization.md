When fuzzing deep, You will  want to be strategic about setting payload positions . For example, for an email field in a PUT request, an API provider may do a pretty decent job at requiring that the contents of the request body match the format of an email address. In other words, anything sent as a value that isn’t an email address might result in the same 400 Bad Request error. Similar restrictions likely apply to integer and Boolean values. If you’ve thoroughly tested a field and it doesn’t yield any interesting results, you may want to leave it out of additional tests or save it for more thorough testing in a separate attack.

Alternatively, to fuzz even deeper into a specific field, you could try to escape whatever restrictions are in place. By escaping, I mean tricking the server’s input sanitization code into processing a payload it should normally restrict. There are a few tricks you could use against restricted fields.

First, try sending something that takes the form of the restricted field (if it’s an email field, include a valid-looking email), add a null byte, and then add another payload position for fuzzing payloads to be inserted. Here’s an example:

```json
"user": "a@b.com%00§test§"
```

Instead of a null byte, try sending a pipe (|), quotes, spaces, and other escape symbols. Better yet, there are enough possible symbols to send that you could add a second payload position for typical escape characters, like this:

```json
"user": "a@b.com§escape§§test§"
```

Use a set of potential escape symbols for the §escape§ payload and the
payload you want to execute as the §test§. To perform this test, use Burp
Suite’s cluster bomb attack, which will cycle through multiple payload lists
and attempt every other payload against it:
```
Escape1                                   Payload1
Escape1                                   Payload2
```

The cluster bomb fuzzing attack is excellent at exhausting certain  combinations of payloads, but be aware that the request quantity will grow exponentially
