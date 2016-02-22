# Restcomm SSO Overview

*Restcomm SSO* is the term we use for the *Restcomm Oauth extension and the integration with Keycloak authorization server*. It's not 100 % accurate it saves a lot of time while typing or speaking :-).

### What is keycloak  ?

Keycloak is a system that secures web applications. It consists of the *authorization server* (AS) and the adapter. AS is where realm, user and role information is saved. The adapter is a set of libraries that is installed within the web application and secure it, i.e. help it implement various aspects of OAuth2 and OpenID Connect protocols.

Although keycloak supports several security constructs, we use it to protect two types of applications. REST applications and UI (javascript) applications.

Management of the authorization server is done either through the Keycloak UI or by using the Keycloak Admin REST API.

Technically keycloak is a web application running on wildfly.

### The theory - how does this work ?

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

#### How are UI/javascript applications (like AdminUI) secured ?

The principles are the same as with REST applications. The implementation is somewhat difference of course and i would say, harder. The adapter is a .js file, adapter configuration is downloaded over http. Other than that:

* The auth token is stored as a javascript variable. It's expiration is tracked so that the user is redirected to the central login page if that happens.
* Interceptors to all ajax requests should be established that will inject the auth token in the authorization header.

*In Restcomm this allows logging in AdminUI but accessing Restcomm REST api or even RVD HTTP api in secure hassle free way.*

#### Central login

Secured applications will reject any request that does not carry valid auth tokens and redirect the user to the Authorization Server. It's the job of the latter to authenticate users and issue tokens. That has the following good or bad consequences:

* No *login* functionality is included in the Client applications.
* No credentials, roles and sensitive information are stored in Client applications (e.g. Restcomm DB).
* A lot of redirecting is going around. Typically from the application to the auth server, from the auth server to a login page and back to the application, but this time carrying a token (or rougly sth that will be exchanged for one...you get the idea).
* Allows the auth server to delegate authentication to another external auth server like accounts.google.com. Interesting and valuable trust constructs can be built that way. Note that this chaining is *trasnaparent* to the Client application. So it's just a matter of configuring Keycloak to do the dirty work.

### The conventions - how Restcomm uses keycloak ?

In keycloak terms, four Restcomm applications are secured, each one consists a separate Client.

* Restcomm REST API
* Admin UI
* RVD HTTP services
* RVD UI

SIP connectors or any non-HTTP protocols used do not fall in this categories and are not secured by keycloak.

#### Identity Instances

Although, from keycloak's point of view these applications are separate entities, there is obviously something that binds the together: they belong to the same *Restcomm instance* (Indeed, the term is still fuzzy. Maybe the term *organization* would be better). All these applications deal with a single logical set of resource, numbers, applications etc. Thus, a unique identifier was born and assigned to them (the set of applications):

it's the **Identity Instance ID**. For example: 0cfea92c

In keycloak terms Identity Instance ID is a prefix added to a Clients' name. For example, for identity instance 0cfea92c the following Clients would be needed:

 * 0cfea92c-restcomm-rest
 * 0cfea92c-restcomm-ui
 * 0cfea92c-restcomm-rvd-rest
 * 0cfea92c-restcomm-rvd-ui

Here is a screenshot of Keycloak UI displaying the set of Clients:

[[images/keycloak_clients.png]]

And this is another screenshot of Keycloak UI displaying the details of xxxx-restcomm-rest Client:

[[images/restcomm_rest_client_details.png]]

The rest of the restcomm applications have their own.

#### Identity Instance registration

In order to secure a restcomm instance two things should happen:

* Create the respective Identity Instance at the keycloak side.
* Configure keycloak adapters in each secured application to point to the respective Client of the new Identity Instance.

This first task is called *instance registration* and involves use of the keycloak Admin REST API to provision all the required entities i.e Clients and Client-specific roles.

The second task involves modifying restcomm configuration stored in DB or the filesystem. The actual adapter configuration is then dynamically generated from it.

#### Account / User linking

Access control in Restcomm was implemented around the *Account* notion. An account was the central entity that was owner of most resources in Restcomm, typically by using the AccountSid as a foreign key in the respective resource. In addition, roles and credentials were stored in the Account entity.

Keycloak on the other hand is built upon the *User* notion. Users are the entities that provide access to physical persons that know their credentials. Users are assigned roles, are having tokens issues on their name etc.

A new convention that maps an *Account* to a *User* has been adopted that is called **linking**. In practice, an account of a registered instance is *linked* to a user U if the *email* attribute of the account contains the *username* of a keycloak user U.

For a linked user to actually be granted access to an Restcomm instance there is an additional step needed in keycloak. The linked user entity should be assigned the client-specific roles that permit access to the set of Client of the instance. This is handled transparently by the Identity Proxy. There is more info on Identity Proxy bellow.

Two new REST methods have been added to handle explicit linking and unlinking of Accounts to Users:

##### POST Accounts/{accountSid}/operations/link
[accountSid, username, create (true/false), friendly_name, password]

##### DELETE Accounts/{accountSid}/operations/link
[accountSid]

**Consinderations**

The following aspects are still under thought and any feedback appreciated:

* Having an operational Account linked to a keycloak user is a two step process involving two REST API calls. The Account should be created first and then linked to the keycloak user.
* An attempt to link an Account to a non-existing user may occur. In this case the the user is created.
* If the user is already is created, it is added the roles required to access the instance. This operation is called an **invite**.

#### User migration

When a restcomm instance is registered with an Authorization Server existing Restcomm accounts are migrated.

#### Identity Proxy

Restcomm does not access keycloak REST API directly. Instead a middleman was employed to do the dirty work and add a level of abstraction and flexibility. That's the Identity Proxy, a required part of the SSO extension. It's mission to offer an easy to use rest API for Restcomm to work with.

Technically, Identity Proxy is a REST web application installed inside keycloak. Thoughts have been made to add a UI to it and move additinal operations there.

**Operations**

* Instance registration
* User creation / removal

### Implementation

#### New hybrid security model

A hybrid security model has been implemented. Both requests either carrying keycloak-issued tokens or carrying legacy restcomm auth_tokens can be authorized. The first type of requests is validated using the keycloak adapter utilities. The second is simply checked against the values stored in the database.

#### Securing a Restcomm endpoint

Access control is done programmatically at the application level. No hidden Request filters or web.xml configuration is in place. A new level has been added to the \*Endpoint class hierarchy that takes control of that. Here is how this goes:

* Any \*Endpoint class that needs to apply security restrictions extends *SecuredEndpoint*.
* Request arriving to secured endpoints will first be scanned for any type of credentials, tokens etc. and UserIdentityContext will be created based of them.
* SecuredEndpont::secure(role) method now takes into account the new security model, maps users to accounts and does all sorts of stuff to reach an authorization decision.
* Actual endpoints can only rely on secure(role) method and some of its variation to protect operations. Futher access to the UserIdentityContext is possible.

#### Singletons

[...]

#### Utility classes

[...]

### Configuration

A number of configuration options have been introduced to tune Restcomm's operation. Most of additions regard restcomm.xml but there is also a new DB-based configuration utility that can store configuration to restcomm_configuration table using a key-value approach.

#### restcomm.xml

Here is a sample restcomm.xml snippet for an Restcomm instance that is secured by identity.restcomm.com:

```
<identity>
  <headless>false</headless>
  <auth-server-base-url>https://identity.restcomm.com</auth-server-base-url>
  <realm-public-key>MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCrVrCuTtArbgaZzL1hvh0xtL5mc7o0NqPVnYXkLvgcwiC3BjLGw1tGEGoJaXDuSaRllobm53JBhjx33UNv+5z/UMG4kytBWxheNVKnL6GgqlNabMaFfPLPCF8kAgKnsi79NMo+n6KnSY8YeUmec/p2vjO2NjsSAVcWEQMVhJ31LwIDAQAB</realm-public-key>
  <migration>
    <method>startup</method>
    <username>administrator@company.com</username>
    <password>RestComm</password>
    <invite-existing-users>true</invite-existing-users>
    <admin-account-sid>ACae6e420f425248d6a26948c17a9e2acf</admin-account-sid>
    <redirect-uris></redirect-uris>
    <!-- <instance-id>xxx</instance-id> -->
  </migration>
</identity>
```

###### idenity/**headless**

Toggle headless mode operation.
* 'true' - operate Restcomm without Authorization server and no AdminUI or RVD functionality
* 'false' (default) - use keycloak authorization server and support for AdminUI and RVD

##### identity/migration/**method**

Migration method to use:
* startup: do the migration/registration when the instance starts from the Bootstrapper class.
* ui: trigger the migration/registration from the AdminUI

##### identity/migration/**username** & password

Creadentials keycloak user that will carry out the instance registration. The same user will become the instance administrator and linked to admin account defined below. This user should exist.

##### identity/migration/**invite-existing-users**

Determines whether existing keycloak users be granted access to this instance (invited) or not. If set to 'false' only newly created users will have access

##### identity/migration/**admin-account-sid**

Restcomm account that will become Administrator when instance is registered. if not provided, no Restcomm account will be linked to the user that does the migration.

##### identity/migration/**redirect-uris**

Url base that will be allowed to redirect to when going through the oauth workflow. Typically, the base (scheme://host:port) of the url used for accessing AdminUI or RVD in your premises should be ok.

##### identity/migration/**instance-id**
*NOT IMPLEMENTED*

Use the specified instead of creating new identity instance in auth server. Put this only if you have already created an instance.

## Unsorted material - WIP

#### Restcomm REST API

What changes in the Restcom REST API. New endpoints, methods and modification of old ones.
[...]

#### RVD identity configuration

How is RVD configured to work with keycloak. Use of restcomm configuration  [...]

#### Bootstrapping

What happens when a new Restcomm/SSO instance starts up and how it ends up secured. Description of the workflow of two options available and request for comments [...].

#### Keycloak adapter deployments

What is a keycloak adapter deployment and what it means in terms of flexibility for Restcomm [...].
