# Including Base64 Authentication in Brute-Force attacks

Some APIs will base64-encode authentication payloads sent tin and API request.There are many  reasons but security is not one of them.You can easily bypass this minor inconvenience. 

If you test an authentication attempt and notice that an API is encoding to base64, its likely  making a comparison to base64 encodes credentials on the back-end. This means you should adjust your attacks to include your base64 payloads 

