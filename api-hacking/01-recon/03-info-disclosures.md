# Finding Information Disclosures

Anything that helps exploitation of our API is considered Information disclosure
IE *Interesting status codes,headers  or user data*.
When making reqs you should review responses for :
1. Software info
2. usernames
3. emails
4. phone numbers
5. password requirements
6. account numbers
7. partner's company names
8. Any information that your target claims useful
>**Ypu can use porch-pirate to get postman credentils**

```bash
porch-pirate -s "docs.coda.com" -l 25 --dump --global
```
