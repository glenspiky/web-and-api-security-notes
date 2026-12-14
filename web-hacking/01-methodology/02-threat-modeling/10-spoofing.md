# Spoofing
Spoofing occurs when and attacker is able to impersonate another user, system or trusted component without legitimately providing that identity.

In bug bounty this usually means breaking the assumptions around how identity is established, represented, or trusted across different parts of an application

If identity can be faked or reused in unintended ways, every downstream authorization decision becomes unreliable

Real world spoofing attacks :
- Reusing auth or session tokens used for one application on another API
- Using tokens that are not bound to a pacific user tenant or client
- Impersonating users by swapping user_id, sub, or email claims in loosely validated tokens
- Forging or replaying signed requests where signature verification is incomplete or misconfigured

>**Force the application to accept  your identity as another legitimate user or trusted system**
