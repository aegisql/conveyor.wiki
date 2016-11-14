# Case study: multi-step login service

User sends to the service three pieces of information
* username
* password
* one-time password token

To fully authenticate the user service must:
* Authenticate user in LDAP with provided username and password
* Retrieve user group settings from LDAP
* Validate one time password token by sending a request to a special service
* Load user's settings from a NoSQL database
* Load Amazon's User profile from the Amazon cloud 
* Build user profile based on all collected information about the user

If all previous steps finished successfully, server must:
* save User's profile in memory, so that if user were inactive for certain period of time, opened session should expire and profile should be deleted. 
* return to the client a unique session ID
* Asynchronously save Session in a NoSQL database for persistence.
* There is a limited time window for all authentication steps.

