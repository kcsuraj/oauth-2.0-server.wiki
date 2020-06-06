**Authorization code** <br/>
This flow is similar to how users sign up into a web application using their Facebook or Google account.

**Implicit** <br/>
This flow requires the client to retrieve an access token directly. It is suitable for web, desktop, and mobile applications that do not include any server component.

**Resource owner password** <br/>
Requires logging in with a username and password. Since in that case, the credentials will be a part of the request, this flow is suitable only for trusted clients (for example, official applications released by the API provider).

**Client Credentials** <br/>