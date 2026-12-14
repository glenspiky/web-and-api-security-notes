# Denial Of Service (DOS)
Denial of service occurs when an attacker can consume disproportionate resources, causing performance degradation or outages

In bug bounty programs, most volumetric DOS are out of scope, but logical or application layer DOS is often in scope when it can be triggered by a single user or request. These issues matter because they abuse normal functionality rather than over whelming the infrastructure.

Real-world denial of service attack:
- Triggering expensive orations with small or repeated requests
- Supplying large or complex payloads that cause expensive processing
- Abusing  background jobs, exports or report generation features
- Causing resource exhaustion through unbounded loops or recursion

>**Exhaust resources or incur excessive cost to degrade application functionality**