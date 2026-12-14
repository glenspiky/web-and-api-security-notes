# Document Notable Objects

**User Object**                   -> Targeted account or impersonation 
**Sensitive data object**   -> Notes, docs, emails, messages etc
**Auth artifacts**               ->  Sessions, tokens, API keys or auth grants
**Transaction objects**     ->  Invoices, Orders, payments

Once key mechanisms and trust boundaries are identified, the next step is to document the notable objects within  the application that could realistically be targeted by an attacker

These objects represent the assets an attacker ultimately wants to control, modify, or access such as accounts, sensitive data, or security-relevant resources. Defining these objects upfront gives the threat model clear targets and keeps testing focused on outcomes that matter

