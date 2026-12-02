They are loud.
They are time consuming .
They are brutish (relying on sheer trial-and-error effort rather than cleverness or logic.)
Check if an API lacks security controls to prevent brute-force attacks.

One of the best ways to fine-tune your brute-force attack is to generate passwords specific to your target. To do this, you could leverage the information revealed in an excessive data exposure vulnerability

Use `wfuzz` to brute-force passwords

```bash

wfuzz -d '{"email":"a@email.com","password":"FUZZ"}' --hc 405 -H 'Content-Type: application/
json' -z file,/home/hapihacker/rockyou.txt http://192.168.195.130:8888/api/v2/auth
```

The `-d` option  allows you to fuzz content that is sent in the body of a POST request
The `-hc` hides response with certain response codes.You do not want to see hundreds of same response codes.It helps you filter out the response you didn't want to see.