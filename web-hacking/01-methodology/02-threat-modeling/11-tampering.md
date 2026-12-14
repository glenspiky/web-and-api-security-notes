# Tampering
Tampering occurs when an attacker alters data that the application assumes to be correct or untouchable

This often happens when servers rely on client-supplied input to enforce state, ownership or bossiness logic.

Even small changes to trusted fields can lead to authorized actions or data corruption.

Real world tampering attacks:
- Changing object IDs to modify or delete another users data
- Altering request parameters that control roles, pricing, or access
- Injecting additional fields into JSON bodies processed by the backend
- Manipulating client-calculated values trusted by the server

>**Modify trusted data you should not control to change application behavior** 