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

Building conveyor is a perfect tool for this kind of tasks. In order keep this study short and clear lets assume that code that provides actual data access is available via following interfaces. 

```java
// This is the class where we keep User's Profile data
// Trivial POJO class with fields, like username, firstName, lastName, role, etc
public class UserInfo {
...
}

interface LdapSource {
   void ldapLogin(String username, String password);
   UserInfo getUserInfo(String username);
}

interface TokenValidation {
   boolean validateToken(String token);
}

interface NoSQLSource {
   UserInfo getUserMethadata(String username);
}

interface SessionSource {
   UserInfo getUserInfo(String token);
   void saveUserInfo(String token, UserInfo userInfo);
}

interface AmazonSource {
   boolean validateAmazonUser(String username);
}
```
We not providing implementation for those interfaces, but we can assume that:
* All external calls are blocking
* Complex things, like socket timeouts, connections, pooling, all hidden behind simple interface and we do not care here about such things.
* External API has no side effects, either return proper value or fail with exception depending on its nature.

 
