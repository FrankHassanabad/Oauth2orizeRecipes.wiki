Different security scenarios 

Listed below are different security scenarios with notes on how each builds more security features than the previous one.  The intent is to keep the text light and the summaries high level.  It's up to you and your needs to decide how much or how little security to implement.

# Basic Authentication

Since OAuth2 is based around [Basic Authentication](http://www.ietf.org/rfc/rfc2617.txt), I will list it first as a "zero implementation" point where you decide to not implement OAuth2 at all.  

![Basic Auth User Sequence Diagram](basic_auth_user.png)

The diagram above shows the basics of when a user authenticates using Basic Authentication.   The API typically looks something like 

```
GET product/API/endpoint HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
```

where czZCaGRSa3F0MzpnWDFmQmF0M2JW is the user id and password Base64 Encoded.  You *must* use Basic Authentication over [SSL](http://tools.ietf.org/html/rfc6101).

Basic Authentication involving multiple devices authenticating

![Basic Auth Device Sequence Diagram](basic_auth_devices.png)

# Client Credentials

Used when a client requests an access token using only its client credentials.  However, you can use this grant type to send user id and passwords in exchange for access tokens.  Typically, you would use the "Resource Owner Password Credentials Grant" below as it was designed specifically for that purpose.  It's a slight misuse to send user id and passwords of users through the Client Credentials Grant, but I'm showing the misuse as it's still possible and viable in certain cases.

![Client Credentials User Sequence Diagram](client_credentials_user.png)

Client Credentials involving multiple devices authenticating

![Client Credentials Device Sequence Diagram](client_credentials_auth_devices.png)

# Resource Owner Password Credentials

![Resource Owner Password Credentials User Sequence Diagram](password_credentials.png)

Resource Owner Password Credentials involving multiple devices authenticating

![Resource Owner Password Credentials Device Sequence Diagram](password_auth_devices.png)