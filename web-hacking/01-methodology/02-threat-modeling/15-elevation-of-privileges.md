# Elevation of privileges

It occurs when an attacker is able to perform  actions reserved for more trusted users, roles or systems

This often results from missing or inconsistent authorization checks, role confusion, or chained flaws mechanisms. In bug bounty, these issues are high impact because they frequently unlock admin functionality, sensitive actions

Real-world elevation of privilege attacks:
- Accessing admin-only APIs or panels as a standard user 
- Performing privileged actions modifying role or permission fields
- Chaining IDOR with weak role enforcement to expand access
- Reaching restricted functionality by bypassing intended user flows

>**Gain capabilities beyond those originally granted
>
