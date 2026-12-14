Once the application's mechanisms and target objects are documented, the next step is to identify the security controls in place and understand how they are actually implemented. This is not about checking boxes its about understanding what protections exists, where they apply and how they shape feasibility of different attack paths. Knowing these controls ahead of time prevents wasted efforts and help you focus on attacks that can realistically be weaponized.

**Common security controls to document:
- Content security policy (CSP) -> Determines whether XXS can be exploited for data or account takeover
- Authentication controls -> Session handling, token lifetimes, re-authentication lifetimes
- Authorization checks    ->Object ownership validation, role enforcement, server-side-access control
- Request protections -> CSRF defenses, rate limits, input validation, and abuse controls

This sets you up to reason not just about what could be vulnerable but whether finding can be turned into a real impact which is exactly what maters in bug bounty
