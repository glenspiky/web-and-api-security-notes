# Security Configurations

Security misconfigs represent a lot of large variety of items. At this stage of your testing, look for:
1. Verbose error messaging 
2. Poor transit encryption
3. Other problematic configurations

## 01. Verbose Errors
Check for error differences for changes which can lead to brute-force attacks

# 02. Poor Transit Encryption
Finding and API int the wild without transit encryption is rare.Always check if and API has a valid transit encryption.
It involves a *man-in-the-middle* attack attack using wire-shark

# 03. Problematic Configurations
Debugging pages are a form of security configurations that can expose plenty of useful info like revealing back-end tech stack.
This is common in newly developed APIs and test environments



