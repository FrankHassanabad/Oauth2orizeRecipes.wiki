This is a simple access token validation endpoint that can use to test access tokens' validity and the amount of expiration time left on the token.  I modeled this endpoint from [Google's validity access token endpoint](https://developers.google.com/accounts/docs/OAuth2UserAgent#validatetoken).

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
