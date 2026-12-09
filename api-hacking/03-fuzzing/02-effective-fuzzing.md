# Effective Fuzzing
Fuzzing successfully requires a careful consideration of the app's likely expectations. For example, Take banking API call intended to allow users to transfer money from one account to another. The request could look something like this:

```http
POST /account/balance/transfer
Host: bank.com
x-access-token: hapi_token
{
"userid": 12345,
"account": 224466,
"transfer":1337.25,
}
```

To fuzz this request, you could easily set up burp suite or wfuzz to submit huge payloads as the userId, account and transfer-amount values. However this could set off defensive mechanisms , resulting in stronger rate limiting or your token being blocked.

Consider the fact that the transfer-amount likely expects a decimal value.Thus you might want to evaluate what happens  when you send the following:
- A value in quadrillions
- String of letters instead of numbers
- A decimal number or a negative number
- Null values like null, (null), `%00, and 0x0
- Symbols like the following: `!@#$%^&*();':''|,.
These requests could easily lead  to verbose errors that reveal more about the application. A value in the quadrillions could additionally cause unhandled SQL database error to be sent back as a response. This one piece of info could help you target values across the API for SQL injection vulnerabilities

Thus, the success of your fuzzing will depend on where you are fuzzing and what you are fuzzing with.The trick is to look for API inputs that are leveraged for a consumer to interact with the application and send input that is likely to result in errors. If these inputs do not have error handling they could lead to exploitation

The types of input to send really depend on the type of input you are attacking. Generically, you can send all sorts of symbols, strings, and numbers that could cause errors, and then you could pivot your attack based on the errors received. All of the following could result in interesting responses:
- Sending an exceptionally  large number when a small number is expected.
- Sending system commands, database queries and other code.
- Sending a string of letters when numbers are expected.
- Sending various symbols (-_\!@#$%^&*();':''|,./?>)
- Sending characters from unexpected languages (漢, さ, Ж, Ѫ, Ѭ, Ѧ, Ѩ, Ѯ)
- 