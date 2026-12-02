# The big 6 Questions

### 01.  How does the application pass data?
- Understanding this will be the cornerstone of how you test for vast categories of bugs and being able to know where to inject payloads

## 02. How/ware does the app talk to the users?
- Is it cookies, APIs, part of their parameter, email, uuid, guid, username
- Understanding how users (yourself and other users) are referenced and where in the application is pivotal to finding several bug classes, most specifically **Access,  Authorization, Logic and Info disclosure bugs** 
## 03. Does the site have multi-tenancy or user levels?
- This will also dictate how can we test for authorization and access bugs
- Tools:  **idorize** 
## 04. Does the app have a unique threat model
- If the application houses more than the standard PII data, it's easy to forget to target that data in your testing
- Example: *API keys, application data for doxing*
## 05. Has there been past security research and volns
- Check whether the target has implemented a patch for a bug that has been already tested and try to bypass the patch
- You can get these bugs on google, hackeone or bugcrowd
## 06. How does the application handle: 
- **XSS ?** : Google the web framework to understand (or test yourself on a custom application)  how it protects from XSS or what the output encoding options it uses
- CSRF?
- Code Injection? (SQL, Template, ++)
> **After googling and find that the application has a strong let's say XSS protection you can stop considering testing for XXS in that application**

 
 
 
 
 