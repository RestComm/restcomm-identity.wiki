In order to access a keycloak secured application, HTTP requests should carry an access token issued by keycloak. This token contains information about logged user, roles, token expiration time and other fields. The token if formated as a JWT (JSON Web Token). Roughly this means it's a JSON object with some predefined properties and support for encryption and digital signature. All this is wrapped in a Base64 string.

More on JWT Tokens: https://en.wikipedia.org/wiki/JSON_Web_Token

Here is an example token in raw format:
<code>eyJhbGciOiJSUzI1NiJ9.eyJqdGkiOiI2OWQwOWVlOS1jNmYzLTQyMWEtYmM3MC00YzNiMTAyMTViY2IiLCJleHAiOjE0NTY4NTI1NDksIm5iZiI6MCwiaWF0IjoxNDU2ODQ4OTQ5LCJpc3MiOiJodHRwczovL2lkZW50aXR5LnJlc3Rjb21tLmNvbS9hdXRoL3JlYWxtcy9yZXN0Y29tbSIsImF1ZCI6IjY5ZjgyZTY4LXJlc3Rjb21tLXVpIiwic3ViIjoiM2I3OTYxN2QtMTNjOS00MjY5LTg3M2UtYmFlNmEyZTM3NmI5IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoiNjlmODJlNjgtcmVzdGNvbW0tdWkiLCJzZXNzaW9uX3N0YXRlIjoiNGEyY2ExNTgtN2IzMS00NDg3LTk0OTktY2EwMmU2MTZkMjIxIiwiY2xpZW50X3Nlc3Npb24iOiI4ZWE0MTZlMi1kMDg5LTQzYzYtOWU3NS0zMjY1ODFiNGQxOTgiLCJhbGxvd2VkLW9yaWdpbnMiOlsiaHR0cDovLzE5Mi4xNjguMS4zOTo4MDgwIl0sInJlc291cmNlX2FjY2VzcyI6eyI2OWY4MmU2OC1yZXN0Y29tbS1yZXN0Ijp7InJvbGVzIjpbIkRldmVsb3BlciJdfSwiNjlmODJlNjgtcmVzdGNvbW0tcnZkIjp7InJvbGVzIjpbIkRldmVsb3BlciJdfSwiYWNjb3VudCI6eyJyb2xlcyI6WyJ2aWV3LXByb2ZpbGUiLCJtYW5hZ2UtYWNjb3VudCJdfSwiNjlmODJlNjgtcmVzdGNvbW0tdWkiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19LCI2OWY4MmU2OC1yZXN0Y29tbS1ydmQtdWkiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19fSwibmFtZSI6Ik9yZXN0aXMgVHNha2lyaWRpcyAiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJvcmVzdGlzLnRzYWtpcmlkaXNAdGVsZXN0YXguY29tIiwiZ2l2ZW5fbmFtZSI6Ik9yZXN0aXMgVHNha2lyaWRpcyJ9.lKQ-MZZ_tBIpTvUpR0F3vNmrQGOBdgQn6mFBL621xeH3ugEsn7ah_8cqGUEZoMpjsIOhFTOMaH_jbnDMv6HO3mk2on0VemjHp_NSOUH4URmMBL1WJnzFqV1WLDBlMuSgVbpnxydiuRPPTsFoak8VMbmJdljtbhr4pXZ9mMEU2h0
</code>

Here is the same token in decoded form:

>{<br>
>  &nbsp;"jti": "69d09ee9-c6f3-421a-bc70-4c3b10215bcb",<br>
>  &nbsp;"<strong>exp</strong>": 1456852549,<br>
>  &nbsp;"nbf": 0,<br>
>  &nbsp;"iat": 1456848949,<br>
>  &nbsp;"iss": &nbsp;"https://identity.restcomm.com/auth/realms/restcomm",<br>
>  &nbsp;"aud": "<strong>69f82e68-restcomm-ui</strong>",<br>
>  &nbsp;"sub": "3b79617d-13c9-4269-873e-bae6a2e376b9",<br>
>  &nbsp;"typ": "Bearer",<br>
>  &nbsp;"azp": "69f82e68-restcomm-ui",<br>
>  &nbsp;"session_state": "4a2ca158-7b31-4487-9499-ca02e616d221",<br>
>  &nbsp;"client_session": "8ea416e2-d089-43c6-9e75-326581b4d198",<br>
>  &nbsp;"<strong>allowed-origins</strong>": [<br>
>  &nbsp;&nbsp;  "http://192.168.1.39:8080"<br>
>  &nbsp;],<br>
>  &nbsp;"<strong>resource_access</strong>": {<br>
>  &nbsp;&nbsp;  "<strong>69f82e68</strong>-restcomm-rest": {<br>
>  &nbsp;&nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>69f82e68</strong>-restcomm-rvd": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "account": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "view-profile",<br>
>  &nbsp;&nbsp;&nbsp;      "manage-account"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>69f82e68</strong>-restcomm-ui": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>69f82e68</strong>-restcomm-rvd-ui": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  }<br>
>  },<br>
>  "name": "Orestis Tsakiridis ",<br>
>  "<strong>preferred_username</strong>": "<strong>orestis.tsakiridis@telestax.com</strong>",<br>
>  "given_name": "Orestis Tsakiridis"<br>
>}

Important points to note here:

* **prefered_username** is the username of logged user. In this case it's *orestis.tsakiridis@telestax.com*
* **exp** field contains the expiration date of the token. It's a unix time that renders to *Tue, 01 Mar 2016 17:15:49 GMT*
* User will be able to access applications 69f82e68-restcomm-rest, 69f82e68-restcomm-rest, 69f82e68-restcomm-rest, 69f82e68-restcomm-rest as a *Developer*. This set of applications *is* Identity Instance 69f82e68.

##### Application level roles

*resource_access* (property) is a term used to refer to application-level roles. A user can also have realm-level roles though such kind of roles are not used in current Restcomm/SSO implementation.

Having application-level roles offers the flexibility to selectively allow a user to access a specific application on a restcomm instance as *Role A* and another application on another instance as *Role B*.

##### Token size considerations

If the same user is invited to access another restcomm instance additional entries will be added to *resource_access*. These entries will contain additional roles granting access to restcomm applications in the new instance.

For example, if the Identity Instance ID of the new instance is **yyyyyyy** the following entries will be added to the token:

> &nbsp;&nbsp;  "<strong>yyyyyyyy</strong>-restcomm-rest": {<br>
>  &nbsp;&nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>yyyyyyyy</strong>-restcomm-rvd": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>yyyyyyyy</strong>-restcomm-ui": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  },<br>
>  &nbsp;  "<strong>yyyyyyyy</strong>-restcomm-rvd-ui": {<br>
>  &nbsp;&nbsp;    "roles": [<br>
>  &nbsp;&nbsp;&nbsp;      "Developer"<br>
>  &nbsp;&nbsp;    ]<br>
>  &nbsp;  }<br>

The token can grow quite large if a user is granted access to several individual instances.

##### Alternatives

Other SSO implementations, such as the one Google uses, have significantly smaller tokens (10-15 charactars at most). It seems the token in such cases is used by the service provider application (the one that wants to protect its resources) as an identifier to further lookup up access control rules (roles etc.) from the authorization server. That would solve the token size but may introduce other considerations regarding additional traffic that would flood authorization server. Further investigation is required to check this traffic considerations and of course keycloak support for it.
