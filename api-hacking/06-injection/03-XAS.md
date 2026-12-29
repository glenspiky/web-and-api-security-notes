# **API Scripting (XAS)**

## **1. What is XAS?**

- **Cross-API Scripting (XAS)** is a form of Cross-Site Scripting (XSS) where malicious content is injected through an API and executed when another web application displays that content.

- It happens when an application trusts API data without properly sanitizing or encoding it.
    

## **2. How XAS works**

1. An attacker submits malicious content through an API.
2. The API accepts and stores or forwards the content.
3. Another web application retrieves the data through an API integration.
4. The application displays the data without proper sanitization.
5. The malicious script executes in the user's browser.
    

## **3. Conditions required for XAS**

XAS is not automatically possible just because an API accepts input. The following conditions must exist:

- **Poor sanitization:** The application does not properly sanitize API-submitted data.
- **Unsafe rendering:** API data is inserted into the webpage in a way that allows script execution.
- **Weak input validation:** The API does not adequately restrict or validate submitted content.
- **Third-party API limitations:** Testing through external APIs may be restricted by request limits or platform rules.

## **4. Where to look for XAS**

- **Third-party API integrations:** Check applications that display content received from external services.
- **Application APIs:** Check whether data submitted directly through an application's API is handled as safely as data submitted through its normal web interface.
- **Content updates:** Pay attention to API endpoints that create or update user-generated content, such as profiles, posts and comments.

```http
POST /api/profile/update HTTP/1.1
Host: hapihackingblog.com
Authorization: hAPI.hacker.token
Content-Type: application/json
{
"fname": "hAPI",
"lname": "Hacker",
"city": "<script>alert("xas")</script>"
```

## **5. Content-Type header**

- APIs use the `Content-Type` header to indicate the format of submitted data.
- Some applications may handle different content types differently.
- If an endpoint accepts HTML content without safely handling it, this may create an opportunity for script injection.

Example header:

```
Content-Type: text/html
```

## **6. XAS vs XSS**

|XSS|XAS|
|---|---|
|Malicious content is commonly submitted through a web application.|Malicious content is submitted through an API.|
|Exploits unsafe handling of input in a webpage.|Exploits unsafe handling of API data in a webpage.|
|Targets browser-side script execution.|Also targets browser-side script execution.|

## **7. Key takeaways**

- XAS is a form of XSS, not an entirely different vulnerability.
- API responses should always be treated as untrusted input.
- Protecting normal web forms is not enough; API endpoints need the same security checks.
- Input validation alone is insufficient. Applications must also use proper output encoding and HTML sanitization.
- XAS can be harder to exploit because several conditions must be met.
- Existing XSS testing knowledge is useful when assessing XAS.
    

**Remember:** An API accepting data does not automatically mean XAS is possible. The vulnerability exists when that data reaches a webpage and is handled in an unsafe way.