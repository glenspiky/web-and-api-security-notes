They always begin with `eyJ.`
The first step to attacking JWT is to decode and analyze it. Check if it contains usernames or IDs. You might get lucky and get JWT that contains a combination of username and password.

The **Header** is base64 encoded value that includes info about the type of token and hashing algorithm used for signing:
```http
{
"alg": "HS256"
"Type": "JWT"
}
```

In this example, the hashing algorithm is HMAC using SHA256. HMAC is primarily used to provide integrity checks similar to digital signatures. SHA256 is a hashing encryption with function developed by the NSA and released in 2001. Another common hashing algorithm you might see is RS256, or RSA, n asymmetric hashing algorithm 

When a JWT uses a **symmetric** key system, both the consumer and provider will have to have a single key. When a JWT uses an **asymmetric** key system, The provider and the consumer will need to have two different keys. Understanding the differences will give you a boost when performing a JWT  algorithm attack

If the algorithm value is "none", the token has not been signed with any hashing algorithm

The **payload** is the data included within the token.The fields within the payload deffer per API but typically contain info used for authorization, such as a username, ID, password, email address, date of token creation (ITA) and a privilege level. A decoded payload should look like the following:
```http
{
"userId":"123",
"name": "hAPI Hacker",
"iat":"234224"
}
```

Finally, the **signature**  is the output of HMAC used for token validation and generated with the algorithm specified in the header. To create the signature, the API base64 encodes the header and payload and then applies the hashing algorithm  and a secret. These secrets can be in form of a password or a secret string, such as a 256-bit key. Without knowledge the secret, the payload of the JWT will remain encoded.

A signature using HS256 will look like the following:

```http
HMACSHA256(
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
thebest1)
```

To help you analyze JWTs, leverage the JSON Web Token Toolkit by using the following command:

```bash
jwt_tool jwt_tool eyghbocibiJIUZZINIISIRSCCI6IkpXUCJ9.eyIzdW1101IxMjMENTY3ODkwIiwibmFtZSI6ImhBuEkg
SGFja2VyIiwiaWFQIjoxNTE2MjM5MDIyfQ.IX-Iz_e1CrPrkel FjArExaZpp3Y2tfawJUFQaNdftFw
Original JWT:
Decoded Token Values:
Token header values:
[+] alg - "HS256"
[+] typ - "JWT"
Token payload values:
[+] sub = "1234567890"
[+] name - "HAPI Hacker"
[+] iat - 1516239022 = TIMESTAMP - 2021-01-17 17:30:22 (UTC)
JWT common timestamps:
iat - Issuedat
exp – Expires
nbf - NotBefore
```

The `jwt_tool` also has a "Playbook Scan" that can be used to targert a web application and scan for common JWT vulnerabilities, you can run this scan using the following:

```bash
jwt_tool -t http://target-site.com/ -rc "Header: JWT_Token" -M
```

