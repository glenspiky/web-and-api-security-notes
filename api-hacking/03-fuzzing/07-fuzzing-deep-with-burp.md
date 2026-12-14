# Fuzzing deep with burp Suite
Whenever you want to deep fuzz I recommend using a web proxy or `wfuzz`

In burp suite you can use intruder to fuzz every header, parameter, query string, endpoint path. along with any item included in the body of the request

```http
PUT /api/user/edit_info HTTP/1.1
Host: 192.168.195.132:8090
Content-Type: application/json
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI...
--snip--
{
"user": "§<email>§",
"pass": "§<string>§",
"id": "§<number>§",
"name": "§<string>§",
"is_admin": "§<boolean>§",
"account_balance": "§<number>§"
}
```

When you are fuzzing, its always good to request  the unexpected:
- If a field expects emails send numbers.
- If a field expects numbers send strings.
- If a field expects a small string send a huge string
- If a field expects a boolean send anything else
Another useful tip is sending the expected value and include a fuzzing attempt following that value. For example, *email fields are fairly predictable, and developers often nail down the input validation to make sure that you are sending a valid-looking email. Since this is the case, when you fuzz an email field, you may receive the same response for all your attempts: “not a valid email.” In this case, check to see what happens if you send a valid-looking email followed by a fuzzing payload. That would look something like this:*

```http
"user": "hapi@hacker.com§test§"
```

If you receive the same response, its time to try another payload or move to a different field.
When fuzzing deep be aware of how many requests you will be sending

If you notice an interesting response, select the result and choose the Response tab to dissect how the API provider responded. In Figure 9-7, fuzzing any field with the payload {}[]|\:";'<>?,./ resulted in an HTTP 400 response code and the response `SyntaxError`: Unexpected token in JSON at position 32.

![[Pasted image 20261211085637.png]]

Once you have an interesting error like this one, you could improve your payloads to narrow down exactly what is causing the error. If you figure out the exact symbol or combination of symbols causing the issue, attempt to pair other payloads with it to see if you can get additional interesting responses. For instance, if the resulting responses indicate a database error, you could use payloads that target those databases. If the error indicates an operating system or specific programming language, use a payload targeting it. In this situation, the error is related to an unexpected JSON token, so it would be interesting to see how this endpoint handles JSON fuzzing payloads and what happens when additional payloads are added.