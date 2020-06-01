`/authorize` <br />
Get the authorization code which will redirect to login screen

`/token` (with grant_type "authorization_code" <br />
Get the access token and refresh token for the exchange of code

`/token` API (with grant_type "refresh_token) <br />
Get the renewed access token for the refresh token passed in as parameter