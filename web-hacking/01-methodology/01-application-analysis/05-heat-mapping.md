# Heat mapping  (hacker intuition) 
It is "Places" inside an application where bad things can normally happen OR Things i want to look at, that may indicate interesting places to explore from a hacker POV

### What Jason looks for(He uses mind map):
File uploads
- Injection
- XSS
- XXE
- SSRF
- RCE

Content Types(filter burp by content types)
- Multipart-forms -> He has never found any that is secure (shell, injections, ++)
- Content type XML 
- APIs 
- CSRF
- Authorization