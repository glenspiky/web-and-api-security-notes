# Information disclosure
 Information disclosure occurs when an application reveals data outside of an attacker's authorized access or intended context
 
This includes both direct exposure of sensitive data and indirect leaks that enable further attacks. In bug bounty hunting, These issues often acts like force multipliers by turning otherwise minor flaws into high impact-compromises.

Real-world info disclosures attacks: 
- Accessing other users' data through IDOR
- APIs returning sensitive fields or metadata beyond what is needed
- Error messages leaking internal IDs, stack traces or access rules
- Downloading private files or docs without proper authorization

>**Exposes information an attacker should not be able to access**