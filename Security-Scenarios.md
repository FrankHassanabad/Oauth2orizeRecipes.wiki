Listed below are different security scenarios with notes on how each builds more security features than the previous one.  The intent is to keep the text lite and the summaries high level.  It's up to you and your needs to decide how much or how little security to implement.

# Basic Authentication

Since major parts of OAuth2 are built on [Basic Authentication](http://www.ietf.org/rfc/rfc2617.txt), I will list it first as a "zero implementation" point where you decide to not implement OAuth2 at all.  

The basics of when a user authenticates using Basic Authentication
![Basic Auth User Sequence Diagram](basic_auth_user.png)

Step 1, Send Basic auth user id and password with API call 
```
GET product/API/endpoint HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
```

Step 2, Receive data on successful authentication
```
{ json data returned }
```

The basics of the user authenticating with multiple devices
![Basic Auth Device Sequence Diagram](basic_auth_devices.png)

Each device must store the user's id and password in memory for the duration of the session because each API call requires the user's id and password to be sent.  If a device wants to remember the user for a longer period of time, such as weeks at a time, that device will have to store the user's id and password securely on the device. 

**PROS:**  
* Simple
* Not many moving parts

**CONS:**  
* You have to store the user's id and password in memory to make API calls
* You have to send the user's id and password each time you make an API call
* Each device is responsible for securely storing the user's id and password if using persistent sessions
* If a device is lost or compromised, the user has to reset their password.  In the interim, an attacker has full access to all systems in which that user's id and password are valid.
* No large well known technology company uses this approach
* Not many medium to small sized technology companies even utilize this approach

# Client Credentials

This is for when a client requests an access token using only its client credentials.  A client is defined as a software program and client credentials is defined as a software program's own password that is separate from a user's password.  Sometimes the client's password is also referred to as its "client secret".  

You can misuse this grant type to send user id and passwords in exchange for access tokens.  Typically, you would use the Resource Owner Password Credentials below as it was designed specifically for that purpose.  I'm showing this misuse as it's still possible to do and slightly simpler than the Resource Owner Password Credentials.

The basics of when a user authenticates using Client Credentials

![Client Credentials User Sequence Diagram](client_credentials_user.png)

A sample API call would look like

Step 1, Send basic auth user id and password
```
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded
grant_type=client_credentials
```

Step 2, Receive access token  
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
{
"access_token":"2YotnFZFEjr1zCsicMWpAA",
"token_type":"bearer",
"expires_in":3600,
}
```

Step 3, Send access token with API call.
```
GET product/API/endpoint HTTP/1.1
Host: server.example.com
Authorization: Bearer 2YotnFZFEjr1zCsicMWpAA
```

Step 4, Receive data on successful authentication
```
{ json data returned }
```

The basics of the user authenticating with multiple devices using Client Credentials

![Client Credentials Device Sequence Diagram](client_credentials_auth_devices.png)

Each device must store the user's access token in memory for the duration of the session because each API call requires the user's access token to be sent.  Each device has a different access token.  Each access token can be individually revoked per device. If a device wants to remember the user for a longer period of time, such as weeks at a time, that device will have to store the user's access token securely on the device.

**PROS:**  
* Simple
* Not many moving parts

**CONS:**  
* You have to store the user's id and password in memory to make API calls
* You have to send the user's id and password each time you make an API call
* Each device is responsible for securely storing the user's id and password if using persistent sessions
* If a device is lost or compromised, the user has to reset their password.  In the interim, an attacker has full access to all systems in which that user's id and password are valid.
* No large well known technology company uses this approach
* Not many medium to small sized technology companies even utilize this approach


# Resource Owner Password Credentials

![Resource Owner Password Credentials User Sequence Diagram](password_credentials.png)

Resource Owner Password Credentials involving multiple devices authenticating

![Resource Owner Password Credentials Device Sequence Diagram](password_auth_devices.png)