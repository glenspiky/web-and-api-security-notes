Many security controls could prevent you from successfully brute-forcing and API's authentication.
**Password spraying** can evade many of these controls by combining a long list of users with a short list of targeted passwords (one less password than he limit) and use those to attempt to log in to many user accounts.

During password spraying long password lists like *rockyou.txt* wont work. Craft a short list of likely passwords taking into account the constraints of the API's provider password policy.

The key to password spraying is to maximize your user list. The more the usernames, the higher your odds of gaining access.