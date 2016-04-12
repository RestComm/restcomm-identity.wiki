This article describes how **GET /Accounts/{email address}** method behaves in various contexts. This behaviour is very critical as it is depended on Restcomm configuration, use of Basic/Bearer tokens, requested account linkage status etc. Clean semantics should be defined and honored.

## Restcomm already configured with keycloak

Restcomm is configured with keycloak and an Identity Instance exists for it. Alice owns a keycloak token and tries to access AdminUI.

<pre>
--> GET /Accounts.json/alice@wonderland
    + Authorization Bearer (alice@wonderland)
</pre>

Restcomm receives a request for an account names alice@wonderland

#### 1. Account exists and is linked

An account for Alice already exists. It has the following properties:

<pre>
{
  email_address : alice@wonderland
  linked : true
}
</pre>

Restcomm returns a **200 OK** with the account details normally.

#### 2. Account exists but is not linked

An account already exists for Alice but is not linked.
<pre>
{
  email_address : alice@wonderland
  linked : false
}
</pre>

Alice can take ownership but she has to prove it using the account's credentials. Restcomm returns a **403 - FORBIDDEN** with the following response body:

<pre>
{
  status: 'not linked'
}
</pre>

AdminUI can rely on the 403/status-unlinked to display user-linking-on-demand challenge screen.

#### 3. An account does not exist with such an email

No account exists with *email_address == alice@wonderland*. Restcomm returns a **401 - UNAUTHORIZED**.

### Basic authentication requests

If a *HTTP Basic credentials* are used instead of a *Bearer* token, a different approach is followed. The legacy access control rules (defined my multitenancy document) used by Restcomm are followed and account linking status is ignored.

## Self-authorized Restcomm (no keycloak present)

In case Restcomm does the authorization by itself the following applies:

  * Either 200, 404 or 401 are returned. No *{status: 'not linked'}* responses here.
  * Bearer tokens are ignored.
  * *linked* Account property is ignored.
