**When is Basic Authorization used vs. Bearer Authorization?**

The Basic and Digest authentication schemes are dedicated to the authentication using a username and a secret.

The Bearer authentication scheme is dedicated to the authentication using a token. Even if this scheme comes from an OAuth2 specification, you can still use it in any other context where tokens are exchange between a client and a server.

Concerning the JWT authentication and as it is a token, the best choice is the Bearer authentication scheme. Nevertheless, nothing prevent you from using a custom scheme that could fit on your requirements.

**What does the JSON Web Token package do?**

JSON Web Token (JWT, sometimes pronounced /dʒɒt/) is an Internet standard for creating data with optional signature and/or optional encryption whose payload holds JSON that asserts some number of claims. The tokens are signed either using a private secret or a public/private key.

**What considerations should we make when creating and storing a SECRET?**

*  Do not embed API keys directly in code. ...

*  Do not store API keys in files inside your application's source tree. ...

*  Set up application and API key restrictions. ...

*  Delete unneeded API keys to minimize exposure to attacks.

*  Regenerate your API keys periodically.

**What is RBAC?**

RBAC is nothing more than the idea of assigning system access to users based on their role within an organization. The system needs of a given workforce are analyzed, with users grouped into roles based on common job responsibilities and system access needs. Access is then assigned to each person based strictly on their role assignment. With tight adherence to access requirements established for each role, access management becomes much easier.

**Benefits of RBAC?**

With the proper implementation of RBAC, the assignment of access rights becomes systematic and repeatable. Further, it is much easier to audit user rights, and to correct any issues identified.

RBAC may sound intimidating, but it can in reality be easy to implement, and will make the ongoing management of access rights much easier and more secure.

**RBAC implementation :**
1. Inventory your systems

2. Analyze your workforce and create roles

3. Assign people to roles

4. Never make one-off changes

5. Audit


