Different security scenarios 

Listed below are different security scenarios with notes on how each builds more security features than the previous one.  The intent is to keep the text light and the summaries high level.  It's up to you and your needs to decide how much or how little security to implement.

# Basic Authentication

Since OAuth2 is based around [Basic Authentication](http://www.ietf.org/rfc/rfc2617.txt), I will list it first as a "zero integration" point where you decide to not use OAuth2 at all.

![Basic Auth User Sequence Diagram](basic_auth_user.png)

Basic Authentication involving multiple devices authenticating

![Basic Auth Device Sequence Diagram](basic_auth_devices.png)

# OAuth2, Client Credentials Grant

# OAuth2, Resource Owner Password Credentials Grant