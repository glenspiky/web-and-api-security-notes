# Repudiation

It occurs when an attacker can perform sensitive actions without those properly logged, attributed or auditable.

When systems fail to record who did what and when, attackers can deny responsibility and defenders lose visibility into abuse.

In bug bounty scenarios, this often amplifies the impact of other bugs by making malicious activities harder to detect or investigate.

Real-world repudiation:
- Modifying or deleting data without generating audit logs
- Performing sensitive actions that are not tied to a user identity
- Triggering background jobs or web hook without attribution
- Replaying requests after logout or session expiration

>**Perform  actions without accountability erase evidence of those actions**

