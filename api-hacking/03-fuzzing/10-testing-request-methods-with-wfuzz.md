# Testing Request Methods With Wfuzz
One practical way to use fuzzing is to determine all the HTTP request methods available for a given API request. You can use several of the tools we have introduced to perform this task, but this section we will use Wfuzz.

First capture the API request
```http
GET /api/v2/account HTTP/1.1
HOST: restfuldev.com
User-Agent: Mozilla/5.0
Accept: application/json
```

next create your request with Wfuzz, using -X  to pacifically fuzz the HTTP method.

```bash
wfuzz -z list,GET-HEAD-POST-PUT-PATCH-TRACE-OPTIONS-CONNECT- -X FUZZ http://testsite.com/api/
v2/account

```

Undocumented functionality is a good find that should be tested for additional vulnerabilities.
