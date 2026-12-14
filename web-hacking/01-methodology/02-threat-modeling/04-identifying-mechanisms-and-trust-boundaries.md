# Identify Mechanisms And Trust Boundaries

- Identify the application's authentication flows, tokens, APIs, background jobs and integrations.
- Identify where trust is placed between components.
- Understand how those trust assumptions could be violated during an attack.

**Key mechanisms:**

1. **Login flow:** Trusts user-provided credentials or tokens to establish an authenticated session.
2. **Change password:** Trusts the current session or re-authentication to authorize the action.
3. **Account recovery/reset:** Trusts email or token-based verification to grant account access.
4. **Role/settings update:** Trusts client-supplied input for functionality and permission checks.