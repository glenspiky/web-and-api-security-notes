# The JWT Crack Attack
The JWT crack attack attempts to crack the secret used for the JWT signature hash, giving us full control over the process of creating our own valid JWTs. Hash-cracking attacks like this to take place offline and do not interact with this provider. we do not need to worry about causing havoc by sending millions of requests to the provider.

You can use a tool like **JWT_Tool** or **hashcat**  to crack JWT secrets.You will feed your hash cracker a list of words. The hash cracker will then hash those words and compare the values to the original hashed signature to determine to one of those words were used as the hash secret

If you’re performing a long-term brute-force attack of every character possibility, you may want to use the dedicated GPUs that power Hashcat instead of JWT_Tool. That being said, JWT_Tool can still test 12 million passwords in under a minute. To perform a JWT Crack attack using

```bash
 jwt_tool <JWT Token> -C -d /wordlist.txt
```

The -C option indicates that you’ll be conducting a hash crack attack and the -d option specifies the dictionary or wordlist you’ll be using against the hash.