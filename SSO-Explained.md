# SSO Explained

### 1. What is keycloak  ?

Keycloak is a system that secures web applications. It consists of the *authorization server* (AS) and the adapter. AS is where realm, user and role information is saved. The adapter is a set of tools that is installed within the web application and secure it, i.e. help it implement various aspects of OAuth2 and OpenID Connect protocols.

Although keycloak supports several security constructs, we use it to protect two types of applications. REST applications and UI (javascript) applications.

### 2. The theory - how does this work ?

#### Clients

Each secured application is represented by the so-called *Client* (CL) in the keycloak realm. The term Client is admittedly generic and ambiguous. Think of it as an entity containing information about the respective applications and how it will be secured. Such information includes:

* A unique name/ID for the application
* Redirect URLs
* Application-specific roles

#### Realms

Realm is a namespace for users, roles and clients. Keycloak can contain many realms and each one is isolated from the other. This implies a vary important fact. A user of a realm can access only clients inside this realm.

*In that sense, if we want to have a single unique scope of usernames/emails we should store them all in a single realm. Single scope is required if we can't to start adding value around the identity notion. The model follows google services: a single account can potentially access any google application or service provided it's granted access to that.*

In practice keeping it all in a single realm allows constructs like "login once, access everywhere: company1.restcomm.com, apps.restcomm.com, cloud.restcomm.com, organizations.restcomm.com".

#### How are REST applications secured ?

In order to secure an REST application the following is required:

1. Create the CL in in keycloak. Either through keycloak Admin REST API of admin console.
2. Make the CL Redirect URLs point back to the application.
3. Install adapter dependencies in the secured REST application. That means copying a set of keycloak*.jars
4. Provide adapter configuration for the adapter to work. Such information includes the Authorization Server url, realm name, realm-public key and Client name.
5. Customize the REST application to use the adapter to secure itself. This can be done either automatically through web.xml (less flexibility) or manually by invoking the proper adapter functions (much much more flexible and currently used).

** Manual Customizations (step 5) **

Manual customization is usually done as follows:
* The *Authorization* header (a.k.a. oauth token) is retrieved from the request and validated.
* Validation makes sure the digital signature is valid and extracts user and role information from the header (token). That's why we need to configure the public key of the realm.
* Further checks and filtering can be applied using roles and username extracted. In Restcomm jargon, this is the *Endpoint:secure()* imlpementation.

#### How are UI, javascript applications (like AdminUI) secured ?

The principles are the same as with REST applications. The implementation is somewhat difference of course and i would say, harder. The adapter is a .js file, adapter configuration is downloaded over http. Other than that:

* The auth token is stored as a javascript variable. It's expiration is tracked so that the user is redirected to the central login page if that happens.
* Interceptors to all ajax requests should be established that will inject the auth token in the authorization header.

*In Restcomm this allows logging in AdminUI but accessing Restcomm REST api or even RVD HTTP api in secure hassle free way.*

#### Central login

Secured applications will reject any request that does not carry valid auth tokens and redirect the user to the Auth Server. It's the job of the latter to authenticate users and issue tokens. That has the following good or bad consequenses:

* No *login* functionality is included in the Client applications.
* No credentials, roles and sensitive information are stored in Client applications (e.g. Restcomm DB).
* A lot of redirecting is going around. Typicall from the application to the auth server, from the auth server to a login page and back to the application, but this time carrying a token (or rougly sth that will be exchanged for one...you get the idea).
* Allows the auth server to delegate authentication to another external auth server like accounts.google.com. Interesting and valuable trust constructs can be built that way. Note that this chaining is *trasnaparent* to the Client application. So it's just a matter of configuring Keycloak to do the dirty work.

### 4. The conventions - SSO Restcomm extension

In keycloak terms, four Restcomm applications are secured, each one as a separate Client.

* Restcomm REST API
* Admin UI
* RVD HTTP services
* RVD UI

SIP connectors or any non-HTTP protocols used do not fall in this categories and are not secured by keycloak.

#### Identity Instances

Although, from keycloak's point of view these applications are separate entities, there is obviously something that binds the together: they belong to the same *Restcomm instance* (Indeed, the term is still fuzzy. Maybe the term *organization* is better). All these applications deal with a single logical set of resource, numbers, applications etc. Thus, a unique identifier was born and assigned to them (the set of applications):

it's the **Identity Instance ID**. For example: 0cfea92c

In keycloak terms the III (Identity Instance ID) is a prefix added to a Clients' name. For example, for identity instance 0cfea92c the following Clients would be needed:

 * 0cfea92c-restcomm-rest
 * 0cfea92c-restcomm-ui
 * 0cfea92c-restcomm-rvd-rest
 * 0cfea92c-restcomm-rvd-ui

Here is a screenshot from Keycloak UI displaying the set of Clients:

[[images/keycloak_clients.png]]
