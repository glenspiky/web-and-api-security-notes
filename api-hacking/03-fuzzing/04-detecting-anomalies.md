# Detecting Anomalies
When fuzzing you are attempting to cause the API or its supporting technologies to send you information that you can leverage in additional attacks. When an API payload is handles properly you should receive  some sort of HTTP response code and message indicating that your fuzzing did not work. For example, sending a request with a string of letters when numbers are expected could result in a simple response like the following:
HTTP/1.1 400 Bad Request

```http
{
"error": "number required"
{
```

From this response to can deduce that the developers configured the API to properly handle requests like yours and prepared a tailored response.

When input is not handled properly and causes an error, the server will
often return that error in the response. For example, if you sent input like
~'!@#$%^&*()-_+ to an endpoint that improperly handles it, you could receive
an error like this:

```http
HTTP/1.1 200 OK
--snip--
SQL Error: There is an error in your SQL syntax.
```

This response immediately reveals that you’re interacting with an API request that does not handle input properly and that the backend of the application is utilizing a SQL database.

You will typically be analyzing hundreds or thousands of  responses  **Not just  3** therefore you need to filter your responses in order to detect anomalies. One way to do this is understand how ordinary responses looks like