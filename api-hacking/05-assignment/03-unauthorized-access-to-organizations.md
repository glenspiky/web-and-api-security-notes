Mass assignment attacks goes beyond making attempts to become and administrator. You could also use mass assignment to gain unauthorized access other organizations. for instance. If your user objects include an organizational group that allows access to company secrets. In this example we've added an "org" variable to our request and turned its value into an attack position we could then fuzz in Burp Suite:

```http

POST /api/v1/register
--snip--
{
"username":"hAPI_hacker",
"email":"hapi@hacker.com",
"org": "§CompanyA§",
"password":"Password1!"
}
```

If you can assign yourself to other organizations, you will likely be able to gain unauthorized access to the other group’s resources. To perform such an attack, you’ll need to know the names or IDs used to identify the companies in requests. If the "org" value was a number, 
you could brute-force its value, like when testing for BOLA, to see how the API responds. 

Do not limit your search for mass assignment vulnerabilities to the account registration process. Other API functions are capable of being vulnerable. Test other endpoints used for resetting passwords; updating account, group, or company profiles; and any other plays where you may be able to assign yourself additional access.
