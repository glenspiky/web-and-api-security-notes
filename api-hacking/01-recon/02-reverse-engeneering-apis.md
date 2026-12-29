It is Good to save Successful authentication requests so that you can repeat them when needed as tokens could be set to expire quickly.
- Save your token to a collection or a variable so that you are able to refer to it quickly
- use ffuf to map out a target’s attack surface as an unauthenticated user, but adding an authentication header (or using a raw request file) will greatly improve your results *refer to*  [[01-kite-runner]]

### Performing Privileged Actions
If you've gained access to an API's doc, any sort of admin actions should grab your attention.
Privileged actions will lead to additional functionality, info and control

### Analyzing API Response
Developers will always leave hints in the API responses when things does not go as planned.
**One of the most important skill you can have as an attacker is the ability to analyse the responses you receive.** 
Always use the API  as intended to see the res before moving into attack mode





