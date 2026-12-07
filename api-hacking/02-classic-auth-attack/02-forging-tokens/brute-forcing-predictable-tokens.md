# Brute-forcing Predictable Tokens
When you’re brute-forcing through combinations of numbers and letters, it is best to minimize the number of variables. The character-level analysis has already informed us that the first nine characters of the token Ab4dt0k3n remain static. The final three characters are the variables, and based on the sample, we can see that they follow a pattern of letter1 + letter2 + number. Moreover, a sample of the tokens tells us that that letter1 only ever
consists of letters between a and d. Observations like this will help minimize the total amount of brute force required.

Burp Suite CE throttles Intruder requests. As a faster, free alternative,
you may want to use Wfuzz, like so:
```bash
$ wfuzz -u vulnexample.com/api/v2/user/dashboard –hc 404 -H "token: Ab4dt0k3nFUZZFUZ2ZFUZ3Z1"
-z list,a-b-c-d -z list,a-b-c-d -z range,0-9

```
