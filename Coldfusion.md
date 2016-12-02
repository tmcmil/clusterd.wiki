ColdFusion is Adobe's web development framework. It supports Java JSP's and Adobe's own CFML (ColdFusion Markup Language). ColdFusion has been plagued with major security issues in the not too distant past. The following provides a quick breakdown:

* CF v9: Trivial authentication bypass on the Admin interface
* CF v6-10: Unauthenticated administrative "hash retrieval" attack
* CF v8: Unauthenticated remote command execution
* CF v6-9: Pass the hash style authentication

If access to the administrative interface can be gained, it is almost guaranteed that remote command execution will follow. Helping with this is the fact that the administrative interface doesn't require a username, only the password.