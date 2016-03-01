# Identity Proxy

Restcomm does not access keycloak REST API directly. Instead a middleman was employed to do the dirty work and add a level of abstraction and flexibility. That's the Identity Proxy, a required part of the SSO extension. It's mission to offer an easy to use rest API for Restcomm to work with.

Technically, Identity Proxy is a REST web application installed inside keycloak. Thoughts have been made to add a UI to it and move additinal operations there.

## Why do we need it ?

Since Identity Proxy translates one REST API to another it makes sense to wonder why don't we let Restcomm talk directly to keycloak and spare the maintenance, deployment and additional trouble introduced with yet another component.

Before answering that, let's see what Restcomm really needs keycloak for.

Keycloak admin REST API is a very rich and powerful api. Any operation that is possible through keycloak is also accessible through this api. You may learn more on its official documentaiton below.

Keycloak Adimin REST API documentation: http://keycloak.github.io/docs/rest-api/index.html

Restcomm (Identity Proxy) only uses a small subset of that. Here is a typical use case of keycloak admin REST api in terms of business logic and API calls involved.

*Business logic*

* **Client creation**

  For any new Restcomm instance a set of Clients need to be created to protect Restcomm and RVD.
* **Client role creation**

  Client-specific roles allow users to access specific Client only. We need to create those to have fine-grained control as to which user can access which Client (e.g. RVD at http://123.123.123.123:8080/restcomm-rvd).

* **User creation**

  Typically, user related workflows such as user registration are handled by keycloak itself. There is a case though when a Restcomm instance with a set of old accounts is migrated to SSO when users need to be created from their account counterparts.

* **User role assignment**

  A user may access Restcomm applications at instance A but not B. At some point the same user can be assigned roles to access instance B too. In addition, newlly created users need to get assigned roles to access their primary instance.

#### API calls

[...]


## API

**Operations**

* Instance registration
* User creation / removal
