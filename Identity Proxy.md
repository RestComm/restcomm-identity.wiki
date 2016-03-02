Restcomm does not access keycloak REST API directly. Instead a middleman was employed to do the dirty work and add a level of abstraction and flexibility. That's the Identity Proxy, a required part of the SSO extension. It's mission to offer an easy to use rest API for Restcomm to work with.

Technically, Identity Proxy is a REST web application installed inside keycloak. Thoughts have been made to add a UI to it and move additinal operations there.

## Operations and API

Identity Proxy deals with *identity instances* and *users*. The following operations are currently supported:

#### Instance endpoint

* **Instance registration**

  Registers a new identity instance. It creates a the set of four Clients with the respective applications roles and grants access to the caller to them. Any valid user in Restcomm realm can call it.

  <code>
    **POST** http://identity.restcomm.com/restcomm-identity/instances?prefix[]=http://...&secret=top-secret-stuff
  </code>

* **Instance removal**

  Deletes an identity instance by removing the respective Clients. Currently any valid user in Restcomm realm can do it. We need to define an access control policy here [...].

  <code>
  **DELETE**
  http://identity.restcomm.com/restcomm-identity/instances/{IdentityInstanceId}
  </code>

* **User invitation to instance**

  Invites a user to a restcomm instance. In practice this means that all roles required to access the applications of an instance are given to the user. The security policy is yet to be defined. An administrator of the operated instance seems like a authorized user to perform this operation.

  <code>
  **POST**
  http://identity.restcomm.com/restcomm-identity/instances/{instanceId}/users/{username}/invite
  </code>

#### User endpoint

* **User creation**

  Creates a user and grants him access to an identity instance. No security policy has been defined for this operation.

  *User creation is typically done by normal user registration to keycloak. It's under discussion whether is should be allowed to be done directly from a restcomm instance. The main glitch has to do with User Migration which we will describe in a separate section of this documentation.*

  <code>
  **POST** http://identity.restcomm.com/restcomm-identity/users<br>
  {...}
  </code>

* **User removal**

  Removes a user. It's under discussion whether this should be an allowed operations to be done from a restcomm instance.

  <code>
  **DELETE** http://identity.restcomm.com/restcomm-identity/users/{username}<br>
  </code>  

## Keycloak REST API

Identity Proxy uses small subset of keycloak REST api to manage keycloak entities. The following operations are used:

* **Client creation**

  For any new Restcomm instance a set of Clients need to be created to protect Restcomm and RVD.

* **Client role creation**

  Client-specific roles allow users to access specific Client only. We need to create those to have fine-grained control as to which user can access which Client (e.g. RVD at http://123.123.123.123:8080/restcomm-rvd).

* **User creation**

  Typically, user related workflows such as user registration are handled by keycloak itself. There is a case though when a Restcomm instance with a set of old accounts is migrated to SSO when users need to be created from their account counterparts.

* **User role assignment**

  A user may access Restcomm applications at instance A but not B. At some point the same user can be assigned roles to access instance B too. In addition, newlly created users need to get assigned roles to access their primary instance.


Here is a trace of all request involved for an instance registration:

[...]

## Why do we need it ?

Since Identity Proxy translates one REST API to another it makes sense to wonder why don't we let Restcomm talk directly to keycloak and spare the maintenance, deployment and additional trouble introduced with yet another component.

[...]
