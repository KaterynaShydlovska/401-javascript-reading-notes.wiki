Write the following steps in the correct order:


1.Register your application to get a client_id and client_secret

2.Ask the client if they want to sign in via a third party

3.Receive authorization code

4.Make a request to a third-party API endpoint

5.Redirect to a third party authentication endpoint

6.Make a request to the access token endpoint

7.Receive access token



What can you do with an authorization code?

The authorization code is a temporary code that the client will exchange for an access token. The code itself is obtained from the authorization server where the user gets a chance to see what the information the client is requesting, and approve or deny the request

What can you do with an access token?

Access tokens are the thing that applications use to make API requests on behalf of a user. The access token represents the authorization of a specific application to access specific parts of a user's data. Access tokens must be kept confidential in transit and in storage.

What’s a benefit of using OAuth instead of your own basic authentication?

It's the most secure flow because you can authenticate the client to redeem the authorization grant, and tokens are never passed through a user-agent. There's not just Implicit and Authorization Code flows, there are additional flows you can do with OAuth.


**Bearer Authorization**

Following a signin attempt your service is able to make a boolean decision as to the success of the attempt.

Rather than continually sending username+password over the internet, or undergoing the long OAuth process, we are able to use a secondary authentication method called “Bearer Token”

Bearer Tokens are encoded JSON objects that “bear” or “contain” enough information for the server to assert that any client request that presents a valid token must have originated from a client that has previously authenticated themselves using either Basic or OAuth.

Bearer Tokens are sent to the user/client after the initial signin process has completed.

Clients must make every subsequent request to the server with that token, in the header

Authorization: Bearer encoded.jsonwebtoken.here

The server opens the token, does the re-authentication, and then grants or denies access

In express servers, this can be done in middleware, in conjunction with a user model