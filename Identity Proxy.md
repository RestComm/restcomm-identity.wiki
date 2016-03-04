Restcomm does not access keycloak REST API directly. Instead a middleman was employed to do the dirty work and add a level of abstraction and flexibility. That's the Identity Proxy, a required part of the SSO extension. It's mission to offer an easy to use rest API for Restcomm to work with.

Technically, Identity Proxy is a REST web application installed inside keycloak. Thoughts have been made to add a UI to it and move additinal operations there.

## Why do we need it ?

Since Identity Proxy translates one REST API to another it makes sense to wonder why don't we let Restcomm talk directly to keycloak and spare the maintenance, deployment and additional trouble introduced with yet another component. Before reaching a conclusion it's crucial to determine what are the keycloak operations (in terms of Admin RESTAPI) really needed by Restcomm for typical workflows and what roles are available to do them.

### Required part of Keycloak REST API

Only a small subset of Keycloak REST API is used:

* **Client creation**

  For any new Restcomm instance a set of Clients need to be created to protect Restcomm and RVD.

* **Client role creation**

  Client-specific roles allow users to access specific Client only. We need to create those to have fine-grained control as to which user can access which Client (e.g. RVD at http://123.123.123.123:8080/restcomm-rvd).

* **User creation**

  Typically, user related workflows such as user registration are handled by keycloak itself. There is a case though when a Restcomm instance with a set of old accounts is migrated to SSO when users need to be created from their account counterparts.

* **User role assignment**

  A user may access Restcomm applications at instance A but not B. At some point the same user can be assigned roles to access instance B too. In addition, newlly created users need to get assigned roles to access their primary instance.

### Keycloak Admin REST API roles

Access to the Admin REST API for a realm R is done through roles defined in built-in *realm-management* Client. This Client is automatically created with a new realm and defines the following roles:

* view-realm - View the realm configuration
* view-users - View users (including details for specific user) in the realm
* view-applications - View applications in the realm
* view-clients - View clients in the realm
* view-events - View events in the realm
* manage-realm - Modify the realm configuration (and delete the realm)
* manage-users - Create, modify and delete users in the realm
* manage-applications - Create, modify and delete applications in the realm
* manage-clients - Create, modify and delete clients in the realm
* create-client - Create client (did not work!)
* manage-events - Enable/disable events, clear logged events and manage event listeners
* realm-admin - All of the above

### Alternative 1 - Directly consuming Keycloak Admin REST API from Restcomm

A Restcomm plugin can be created that will directly talk to the Admin REST API. Operations will be done on behalf of a keycloak user with powerful roles such as manage-users and manage-clients.

##### Pros

* The logic will all be contained in a single place with existing practices already established by restcomm. DB will be readily available for features that may need persistence.
* No external application application is required to maintain.

##### Cons

* *manage-clients* and *manage-users* needed are much too powerful roles to be given to any user that registers an instance. Such a user won't be isolated to his own instance but will be allowed to mess with any other instance's Clients. Allowing role addition makes things even worse.

* A central authorization server will be used by a lot of Restcomm instances in addition to those living in the cloud. A close coupling of Restcomm with the auth server can cause issues if keycloak is upgraded and changes have been introduced in the API (though very unlikely). ALL instances should be upgraded in such case.

### Alternative 2 - Use of Proxy Identity application

As already noted, the use of a proxy application was preferred. The application offers its own HTTP api that is consumed by Restcomm.

##### Pros

* Implementation of own security scheme with custom roles. Assigning these roles to a user will allow the user to perform only the operation these roles were designed for and nothing more.
* Looser coupling between Restcomm and Keycloak.
  * Encapsulation of keycloak security logic in a single place outside Restcomm. Keycloak API complexity and semantics are hidden from Restcomm. All it needs to know is *who to trust*, understand tokens and *respect roles*.
  * Keycloak upgrades should be easier since Restcomm doesn't need to worry about changes (at least not regarding the Admin API).
* Troubleshooting should be easier since there will be single place to look for.
* Flexibility. Having a custom application handling instance registration allows a number of interesting possibilities. For example:
  * Keep track of instance registrations done by a user and enforce quotas on that.
  * Control number of users invited to use an instance.
  * Notifications.

  Some of these may be possible through built-in keycloak mechanisms such as Events etc. though.

##### Cons

* Yet another application to create, debug test etc.
* Concerns for deployment and maintenance.
* More complex setup and deployment.



Working with the Admin REST API to create and further modify Clients add roles etc. will require the use of powerful roles like *manage-realm* and *

Here is a trace of all request involved for an instance registration:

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



[...]



[...]
