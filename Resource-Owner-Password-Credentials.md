Here I'll show how to test Authorization Server with the grant type of Resource Owner Password Credentials.  

References from the RFC:     
[Resource Owner Password Credentials](http://tools.ietf.org/html/rfc6749#section-1.3.3)  
[Resource Owner Password Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.3)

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

In your Advanced Rest Client use this URL with POST
```html
https://localhost:3000/oauth/token
```

In the header section add the key of Authorization with the value of the client id and client secret of one of the clients, separated by a ":" and base64 encoded.  You can use any online base64 encoder like this [one](http://www.motobit.com/util/base64-decoder-encoder.asp) to help you out.

It will look like this in Raw if you're using "abc123:ssh-secret"

```
Authorization: Basic YWJjMTIzOnNzaC1zZWNyZXQ=
```

In the payload section you want to set the Content-Type header to application/x-www-form-urlencoded and this to the raw payload
```html
grant_type=password&username=bob&password=secret&scope=offline_access
```

Click send and you should get back your access token that looks like this
```json
{
"access_token": "lTCGXgP0K6w2NTz9Zgi9UuBRgGc2dnWEwXsMUAmHz0V2aiKqLtoEFskhxWaGARgXHv3aDnzqfcxZ6IInVHt0R6yaszPmVhhGFKEPMs6Q2i3HJ8XA0KyoGd103zxlk0Gz5fKhHZOgO6n5qa0B0qKS2PYewn8bFkvT04sPxY4DDzQFhjuO4sRahoPV3OazMpomUWBNCEKrFSTjfgIRvfvqiOpDFcfT3Mj0hphcbSS5MLZWL2zkWWXC6AndXgbO7njk",
"refresh_token": "c9pEaQvTXmJKm0CC5Aqu84HHvh2fDvxJ0LwAyf5Gn2IvwWxomK3V66WqAj0EiFBGDIwIQBm5TADAkoXlbuOSl2dEXBNs38k7Cl8G4aqFrJZXkBhpuB4oxGpCLAhndbSSX05cGfq1uNEAk3cRXKK7EHnLnYCJ2J5RfHaQwKVss8YFBrbpYEdODZ0Y0rKzKn0vNW3GSkhqIh7HnypqrKyH3054Qz8omPD9KZD1uBlFFM2aQH88qHMRV2X1zO2u0ViT",
"expires_in": 3600,
"token_type": "bearer"
}
```

From here you exchange the access token for access to a resource.  We'll access the api/userinfo resource.  In your Advanced Rest Client use this URL with GET

```html
https://localhost:3000/api/userinfo
```

In the header section add the key of Authorization with the value of your access_token.  It will look like this in Raw

```
Authorization: Bearer lTCGXgP0K6w2NTz9Zgi9UuBRgGc2dnWEwXsMUAmHz0V2aiKqLtoEFskhxWaGARgXHv3aDnzqfcxZ6IInVHt0R6yaszPmVhhGFKEPMs6Q2i3HJ8XA0KyoGd103zxlk0Gz5fKhHZOgO6n5qa0B0qKS2PYewn8bFkvT04sPxY4DDzQFhjuO4sRahoPV3OazMpomUWBNCEKrFSTjfgIRvfvqiOpDFcfT3Mj0hphcbSS5MLZWL2zkWWXC6AndXgbO7njk
```

You should then get back your user id like so

```json
{
"user_id": "1",
"name": "Bob Smith",
"scope": "*"
}
```

The scope=offline_access is optional above and by default if it is left out you will not get a refresh token.  However, if you do get a refresh token and want to retrieve an access token from it then you would use the same token endpoint above.  In the header section add the key of Authorization with the value of the client id and client secret of one of the clients, separated by a ":" and base64 encoded.  You can use any online base64 encoder like this [one](http://www.motobit.com/util/base64-decoder-encoder.asp) to help you out.

It will look like this in Raw if you're using "abc123:ssh-secret"

```
Authorization: Basic YWJjMTIzOnNzaC1zZWNyZXQ=
```

Then do a POST using the URL of

```html
https://localhost:3000/oauth/token
```

The Raw payload of:

```html
grant_type=refresh_token&refresh_token=c9pEaQvTXmJKm0CC5Aqu84HHvh2fDvxJ0LwAyf5Gn2IvwWxomK3V66WqAj0EiFBGDIwIQBm5TADAkoXlbuOSl2dEXBNs38k7Cl8G4aqFrJZXkBhpuB4oxGpCLAhndbSSX05cGfq1uNEAk3cRXKK7EHnLnYCJ2J5RfHaQwKVss8YFBrbpYEdODZ0Y0rKzKn0vNW3GSkhqIh7HnypqrKyH3054Qz8omPD9KZD1uBlFFM2aQH88qHMRV2X1zO2u0ViT
```

And set your content-type to: application/x-www-form-urlencoded  
Then you'll get back your token which will look like this:

```json
{
"access_token": "NCjOmSY1Lat3crhi6325sJ3BWjSde0619QDIWlE0qGvoYu7da3OihpxecBapA87HswLqMWuRSrQI2wiTDlkas4NWLbOFjnd9ljFsXLJEqrkJCi9sfG9rg9Fn0MgROQ44qY4cTJDtVEFENFxLyKof2ItibkMUFB8tMt42CAHBI5tUXbeJuztZNoUD2eURwnIhzlD6QAAo8j24wvmkcBxiRAdmDy22SPkoBP3iQyeFPrR1gJ6ZYRR5vWuC6TFSm9F4",
"expires_in": 3600,
"token_type": "bearer"
}
```

And there you go, Enjoy!