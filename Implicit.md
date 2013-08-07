Here I'll show how to test Authorization Server with the grant type of Implicit.  

References from the RFC:     
[Implicit](http://tools.ietf.org/html/rfc6749#section-1.3.2)  
[Implicit Grant](http://tools.ietf.org/html/rfc6749#section-4.2)

For this to work you will need to install the [Advanced Rest Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo?hl=en-US) for some of these steps.

Install dependencies and run the authorization node server

```
cd Oauth2orizeRecipes/authorization-server
npm install
node app.js
```

If you open your browser and go to

```html
https://localhost:3000
```

You should see the plain text of 

```
OAuth 2.0 Authorization Server
```

which means it's up and running

Put this directly into your browser

```html
https://localhost:3000/dialog/authorize?redirect_uri=https://localhost:3000&response_type=token&client_id=abc123
```

You should then get back a decision option.  The decision option will have the text and two buttons of

```
Hi Bob Smith!

Samplr is requesting access to your account.

Do you approve?
[Allow] [Deny]
```

Click the [Allow] button and you will be redirected back to your above redirect_uri with the access token attached as a query parameter like so

```html
https://localhost:3000/#access_token=w7wVoFWCdnHveY4d6z6eBpkWbYNt5pxPVTq2algty3GiedVvpzNjp80hPFiX2yInN0HaLTCRBYMOAyLjGto8Ij4kt2J7TIbA7abmpQpA7q0FrsrHvLTdhDbwuBwn7pfqwJWHS2Q9KImkq2NHO6YdnSfueaZa2s2DH6pedX81AoKeXnJDQAfYVcOlMSUHWem7sECWDasornKejhYChkMNt76pMt1TGNNZwnzFzJqSifXeDyUHhq6cGHavP4WDWyxD&expires_in=3600&token_type=bearer
```

From here you exchange the access token for access to a resource.  We'll access the api/userinfo resource.  In your Advanced Rest Client use this URL with GET

```html
https://localhost:3000/api/userinfo
```

In the header section add the key of Authorization with the value of your access_token.  It will look like this in Raw

```
Authorization: Bearer w7wVoFWCdnHveY4d6z6eBpkWbYNt5pxPVTq2algty3GiedVvpzNjp80hPFiX2yInN0HaLTCRBYMOAyLjGto8Ij4kt2J7TIbA7abmpQpA7q0FrsrHvLTdhDbwuBwn7pfqwJWHS2Q9KImkq2NHO6YdnSfueaZa2s2DH6pedX81AoKeXnJDQAfYVcOlMSUHWem7sECWDasornKejhYChkMNt76pMt1TGNNZwnzFzJqSifXeDyUHhq6cGHavP4WDWyxD
```

You should then get back your user id like so

```json
{
"user_id": "1",
"name": "Bob Smith",
"scope": "*"
}
```

And there you go, Enjoy!