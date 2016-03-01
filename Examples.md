### Examples

#### Tracing requests for Number retrieval in Admin UI

Here is a breakdown of a use case where a user logs into AdminUI and navigates to *Numbers* in order to check what incoming phone numbers he has. Most requests between the user's browser, Restcomm and Keycloak are described.

**1**. User tries to access AdminUI and is redirected to Keycloak login screen. He provides his credentials and redirected back to AdminUI, this time with an authorization code. Here is the last redirecting request:

<pre>
GET http://192.168.1.39:8080/?code=SKM8AcxhpdRFJFl005Jnc73nm5tz2NHgmFYANiSBHb4.8ea416e2-d089-43c6-9e75-326581b4d198&state=6fd530f3-c8a8-4fe6-863b-c7fb1411ac34
</pre>

**2**. AdminUI Adapter detects the authorization code in the previous URL and contacts keycloak to exchange it for an actual acess_token:

<pre>
POST
https://identity.restcomm.com/auth/realms/restcomm/protocol/openid-connect/token
</pre>

Request body:
<pre>
code:SKM8AcxhpdRFJFl005Jnc73nm5tz2NHgmFYANiSBHb4.8ea416e2-d089-43c6-9e75-326581b4d198
grant_type:authorization_code
client_id:69f82e68-restcomm-ui
redirect_uri:http://192.168.1.39:8080/
</pre>

Here is the response containing both an access token and a refresh token:

<pre>
{"access_token":"eyJhbGciOiJSUzI1NiJ9.eyJqdGkiOiI2OWQwOWVlOS1
jNmYzLTQyMWEtYmM3MC00YzNiMTAyMTViY2IiLCJleHAiOjE0NTY4NTI1NDks
Im5iZiI6MCwiaWF0IjoxNDU2ODQ4OTQ5LCJpc3MiOiJodHRwczovL2lkZW50a
XR5LnJlc3Rjb21tLmNvbS9hdXRoL3JlYWxtcy9yZXN0Y29tbSIsImF1ZCI6Ij
Y5ZjgyZTY4LXJlc3Rjb21tLXVpIiwic3ViIjoiM2I3OTYxN2QtMTNjOS00MjY
5LTg3M2UtYmFlNmEyZTM3NmI5IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoiNjlm
ODJlNjgtcmVzdGNvbW0tdWkiLCJzZXNzaW9uX3N0YXRlIjoiNGEyY2ExNTgtN
2IzMS00NDg3LTk0OTktY2EwMmU2MTZkMjIxIiwiY2xpZW50X3Nlc3Npb24iOi
I4ZWE0MTZlMi1kMDg5LTQzYzYtOWU3NS0zMjY1ODFiNGQxOTgiLCJhbGxvd2V
kLW9yaWdpbnMiOlsiaHR0cDovLzE5Mi4xNjguMS4zOTo4MDgwIl0sInJlc291
cmNlX2FjY2VzcyI6eyI2OWY4MmU2OC1yZXN0Y29tbS1yZXN0Ijp7InJvbGVzI
jpbIkRldmVsb3BlciJdfSwiNjlmODJlNjgtcmVzdGNvbW0tcnZkIjp7InJvbG
VzIjpbIkRldmVsb3BlciJdfSwiYWNjb3VudCI6eyJyb2xlcyI6WyJ2aWV3LXB
yb2ZpbGUiLCJtYW5hZ2UtYWNjb3VudCJdfSwiNjlmODJlNjgtcmVzdGNvbW0t
dWkiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19LCI2OWY4MmU2OC1yZXN0Y29tb
S1ydmQtdWkiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19fSwibmFtZSI6Ik9yZX
N0aXMgVHNha2lyaWRpcyAiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJvcmVzdGl
zLnRzYWtpcmlkaXNAdGVsZXN0YXguY29tIiwiZ2l2ZW5fbmFtZSI6Ik9yZXN0
aXMgVHNha2lyaWRpcyJ9.lKQ-MZZ_tBIpTvUpR0F3vNmrQGOBdgQn6mFBL621
xeH3ugEsn7ah_8cqGUEZoMpjsIOhFTOMaH_jbnDMv6HO3mk2on0VemjHp_NSO
UH4URmMBL1WJnzFqV1WLDBlMuSgVbpnxydiuRPPTsFoak8VMbmJdljtbhr4pX
Z9mMEU2h0","expires_in":3600,"refresh_expires_in":3000,"refre
sh_token":"eyJhbGciOiJSUzI1NiJ9.eyJqdGkiOiJjZjY0ZWVjZC1iYjg4L
TRmMGMtOTcwMi1kZjZlNTk0N2NlMjYiLCJleHAiOjE0NTY4NTE5NDksIm5iZi
I6MCwiaWF0IjoxNDU2ODQ4OTQ5LCJpc3MiOiJodHRwczovL2lkZW50aXR5LnJ
lc3Rjb21tLmNvbS9hdXRoL3JlYWxtcy9yZXN0Y29tbSIsImF1ZCI6bnVsbCwi
c3ViIjoiM2I3OTYxN2QtMTNjOS00MjY5LTg3M2UtYmFlNmEyZTM3NmI5Iiwid
HlwIjoiUmVmcmVzaCIsImF6cCI6IjY5ZjgyZTY4LXJlc3Rjb21tLXVpIiwic2
Vzc2lvbl9zdGF0ZSI6IjRhMmNhMTU4LTdiMzEtNDQ4Ny05NDk5LWNhMDJlNjE
2ZDIyMSIsImNsaWVudF9zZXNzaW9uIjoiOGVhNDE2ZTItZDA4OS00M2M2LTll
NzUtMzI2NTgxYjRkMTk4IiwicmVzb3VyY2VfYWNjZXNzIjp7IjY5ZjgyZTY4L
XJlc3Rjb21tLXJlc3QiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19LCI2OWY4Mm
U2OC1yZXN0Y29tbS1ydmQiOnsicm9sZXMiOlsiRGV2ZWxvcGVyIl19LCJhY2N
vdW50Ijp7InJvbGVzIjpbInZpZXctcHJvZmlsZSIsIm1hbmFnZS1hY2NvdW50
Il19LCI2OWY4MmU2OC1yZXN0Y29tbS11aSI6eyJyb2xlcyI6WyJEZXZlbG9wZ
XIiXX0sIjY5ZjgyZTY4LXJlc3Rjb21tLXJ2ZC11aSI6eyJyb2xlcyI6WyJEZX
ZlbG9wZXIiXX19fQ.pmMlnhzeicziM36CyzG08rLNDz2ep6JGZ2tKvKdyROTK
8egODLYZnzpUjWO_YW-sdMrd8EhP4ZykSYQaxZn0dgrSeISz3nRwCev8ysEcJ
v10EiRd2DQJMBCAEeCLeHlWUlNspTQlf1y1Wf_5DU9kdHn1FYTEDGDGIwtFjd
HjoaE","token_type":"bearer","id_token":"eyJhbGciOiJSUzI1NiJ9
.eyJqdGkiOiJlZTVjNTUzYi0zY2VkLTRmYTYtYTZmNC1iODljMTM3MTUwYTEi
LCJleHAiOjE0NTY4NTI1NDksIm5iZiI6MCwiaWF0IjoxNDU2ODQ4OTQ5LCJpc
3MiOiJodHRwczovL2lkZW50aXR5LnJlc3Rjb21tLmNvbS9hdXRoL3JlYWxtcy
9yZXN0Y29tbSIsImF1ZCI6IjY5ZjgyZTY4LXJlc3Rjb21tLXVpIiwic3ViIjo
iM2I3OTYxN2QtMTNjOS00MjY5LTg3M2UtYmFlNmEyZTM3NmI5IiwidHlwIjoi
SUQiLCJhenAiOiI2OWY4MmU2OC1yZXN0Y29tbS11aSIsInNlc3Npb25fc3Rhd
GUiOiI0YTJjYTE1OC03YjMxLTQ0ODctOTQ5OS1jYTAyZTYxNmQyMjEiLCJuYW
1lIjoiT3Jlc3RpcyBUc2FraXJpZGlzICIsInByZWZlcnJlZF91c2VybmFtZSI
6Im9yZXN0aXMudHNha2lyaWRpc0B0ZWxlc3RheC5jb20iLCJnaXZlbl9uYW1l
IjoiT3Jlc3RpcyBUc2FraXJpZGlzIn0.eEYv1i5xPD9-w5SpYZBYAsaaP4ZFK
SGghI_Cp7V8NbnTEl6wFU1-7-AA9cPmfRwkSGa0n-DpkNt87RCzLgQwHyfmW_
k49od9EB6FUPXDgb51IhMaSx8_4SW7hMm9xKczUXlbcOoM08LCKffYFtqxuw6
eFNYZdBo9cA_ahidv9iE","not-before-policy":1443621076,"session
-state":"4a2ca158-7b31-4487-9499-ca02e616d221"}
</pre>

Note the *access token* size. It's 1274 characters long.

Here is the decoded *access token* in its plaintext form:

<pre>
{
  "jti": "69d09ee9-c6f3-421a-bc70-4c3b10215bcb",
  "exp": 1456852549,
  "nbf": 0,
  "iat": 1456848949,
  "iss": "https://identity.restcomm.com/auth/realms/restcomm",
  "aud": "69f82e68-restcomm-ui",
  "sub": "3b79617d-13c9-4269-873e-bae6a2e376b9",
  "typ": "Bearer",
  "azp": "69f82e68-restcomm-ui",
  "session_state": "4a2ca158-7b31-4487-9499-ca02e616d221",
  "client_session": "8ea416e2-d089-43c6-9e75-326581b4d198",
  "allowed-origins": [
    "http://192.168.1.39:8080"
  ],
  "resource_access": {
    "69f82e68-restcomm-rest": {
      "roles": [
        "Developer"
      ]
    },
    "69f82e68-restcomm-rvd": {
      "roles": [
        "Developer"
      ]
    },
    "account": {
      "roles": [
        "view-profile",
        "manage-account"
      ]
    },
    "69f82e68-restcomm-ui": {
      "roles": [
        "Developer"
      ]
    },
    "69f82e68-restcomm-rvd-ui": {
      "roles": [
        "Developer"
      ]
    }
  },
  "name": "Orestis Tsakiridis ",
  "preferred_username": "orestis.tsakiridis@telestax.com",
  "given_name": "Orestis Tsakiridis"
}
</pre>

**3**. Now that the access token is issued, it can be used to authorize any request to Restcomm or other Clients. It will be added as an Authorization HTTP header. Here is the request sent to Restcomm to retrieve account information for user orestis.tsakiridis@telestax.com:

<pre>
GET
http://192.168.1.39:8080/restcomm/2012-04-24/Accounts.json/orestis.tsakiridis@telestax.com
</pre>

The request will contain the following header:

<pre>
Authorization:Bearer
eyJhbGciOiJSUzI1NiJ9.eyJqdGkiOiI2OWQwOWVlOS1jNmYzLTQyMWEtYmM3
MC00YzNiMTAyMTViY2IiLCJleHAiOjE0NTY4NTI1NDksIm5iZiI6MCwiaWF0I
joxNDU2ODQ4OTQ5LCJpc3MiOiJodHRwczovL2lkZW50aXR5LnJlc3Rjb21tLm
NvbS9hdXRoL3JlYWxtcy9yZXN0Y29tbSIsImF1ZCI6IjY5ZjgyZTY4LXJlc3R
jb21tLXVpIiwic3ViIjoiM2I3OTYxN2QtMTNjOS00MjY5LTg3M2UtYmFlNmEy
ZTM3NmI5IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoiNjlmODJlNjgtcmVzdGNvb
W0tdWkiLCJzZXNzaW9uX3N0YXRlIjoiNGEyY2ExNTgtN2IzMS00NDg3LTk0OT
ktY2EwMmU2MTZkMjIxIiwiY2xpZW50X3Nlc3Npb24iOiI4ZWE0MTZlMi1kMDg
5LTQzYzYtOWU3NS0zMjY1ODFiNGQxOTgiLCJhbGxvd2VkLW9yaWdpbnMiOlsi
aHR0cDovLzE5Mi4xNjguMS4zOTo4MDgwIl0sInJlc291cmNlX2FjY2VzcyI6e
yI2OWY4MmU2OC1yZXN0Y29tbS1yZXN0Ijp7InJvbGVzIjpbIkRldmVsb3Blci
JdfSwiNjlmODJlNjgtcmVzdGNvbW0tcnZkIjp7InJvbGVzIjpbIkRldmVsb3B
lciJdfSwiYWNjb3VudCI6eyJyb2xlcyI6WyJ2aWV3LXByb2ZpbGUiLCJtYW5h
Z2UtYWNjb3VudCJdfSwiNjlmODJlNjgtcmVzdGNvbW0tdWkiOnsicm9sZXMiO
lsiRGV2ZWxvcGVyIl19LCI2OWY4MmU2OC1yZXN0Y29tbS1ydmQtdWkiOnsicm
9sZXMiOlsiRGV2ZWxvcGVyIl19fSwibmFtZSI6Ik9yZXN0aXMgVHNha2lyaWR
pcyAiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJvcmVzdGlzLnRzYWtpcmlkaXNA
dGVsZXN0YXguY29tIiwiZ2l2ZW5fbmFtZSI6Ik9yZXN0aXMgVHNha2lyaWRpc
yJ9.lKQ-MZZ_tBIpTvUpR0F3vNmrQGOBdgQn6mFBL621xeH3ugEsn7ah_8cqG
UEZoMpjsIOhFTOMaH_jbnDMv6HO3mk2on0VemjHp_NSOUH4URmMBL1WJnzFqV
1WLDBlMuSgVbpnxydiuRPPTsFoak8VMbmJdljtbhr4pXZ9mMEU2h0
</pre>

Here is the account information returned as a response:
<pre>
{
  "sid": "AC58fa5d2691d347c6ba2936b4a3622bf5",
  "friendly_name": "Orestis Tsakiridis",
  "email_address": "orestis.tsakiridis@telestax.com",
  "type": "Full",
  "status": "active",
  "date_created": "Tue, 1 Mar 2016 18:07:59 +0200",
  "date_updated": "Tue, 1 Mar 2016 18:09:47 +0200",
  "auth_token": "bd65d3448c5247af94f0bc49b0e1a4d7",
  "uri": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5.json",
  "subresource_uris": {
    "available_phone_numbers": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/AvailablePhoneNumbers.json",
    "calls": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Calls.json",
    "conferences": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Conferences.json",
    "incoming_phone_numbers": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/IncomingPhoneNumbers.json",
    "notifications": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Notifications.json",
    "outgoing_caller_ids": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/OutgoingCallerIds.json",
    "recordings": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Recordings.json",
    "sandbox": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Sandbox.json",
    "sms_messages": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/SMS/Messages.json",
    "transcriptions": "/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/Transcriptions.json"
  }
}
</pre>

**4.** When user clicks on *Numbers*, AdminUI will make the following  to Restcomm:

<pre>
GET
http://192.168.1.39:8080/restcomm/2012-04-24/Accounts/AC58fa5d2691d347c6ba2936b4a3622bf5/IncomingPhoneNumbers.json
</pre>

Again, the same access token will be included as an HTTP header:

<pre>
Authorization:Bearer
eyJhbGciOiJSUzI1NiJ9.eyJqdGkiOiI2OWQwOWVlOS1jNmYzLTQyMWEtYmM3
MC00YzNiMTAyMTViY2IiLCJleHAiOjE0NTY4NTI1NDksIm5iZiI6MCwiaWF0I
joxNDU2ODQ4OTQ5LCJpc3MiOiJodHRwczovL2lkZW50aXR5LnJlc3Rjb21tLm
NvbS9hdXRoL3JlYWxtcy9yZXN0Y29tbSIsImF1ZCI6IjY5ZjgyZTY4LXJlc3R
jb21tLXVpIiwic3ViIjoiM2I3OTYxN2QtMTNjOS00MjY5LTg3M2UtYmFlNmEy
ZTM3NmI5IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoiNjlmODJlNjgtcmVzdGNvb
W0tdWkiLCJzZXNzaW9uX3N0YXRlIjoiNGEyY2ExNTgtN2IzMS00NDg3LTk0OT
ktY2EwMmU2MTZkMjIxIiwiY2xpZW50X3Nlc3Npb24iOiI4ZWE0MTZlMi1kMDg
5LTQzYzYtOWU3NS0zMjY1ODFiNGQxOTgiLCJhbGxvd2VkLW9yaWdpbnMiOlsi
aHR0cDovLzE5Mi4xNjguMS4zOTo4MDgwIl0sInJlc291cmNlX2FjY2VzcyI6e
yI2OWY4MmU2OC1yZXN0Y29tbS1yZXN0Ijp7InJvbGVzIjpbIkRldmVsb3Blci
JdfSwiNjlmODJlNjgtcmVzdGNvbW0tcnZkIjp7InJvbGVzIjpbIkRldmVsb3B
lciJdfSwiYWNjb3VudCI6eyJyb2xlcyI6WyJ2aWV3LXByb2ZpbGUiLCJtYW5h
Z2UtYWNjb3VudCJdfSwiNjlmODJlNjgtcmVzdGNvbW0tdWkiOnsicm9sZXMiO
lsiRGV2ZWxvcGVyIl19LCI2OWY4MmU2OC1yZXN0Y29tbS1ydmQtdWkiOnsicm
9sZXMiOlsiRGV2ZWxvcGVyIl19fSwibmFtZSI6Ik9yZXN0aXMgVHNha2lyaWR
pcyAiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJvcmVzdGlzLnRzYWtpcmlkaXNA
dGVsZXN0YXguY29tIiwiZ2l2ZW5fbmFtZSI6Ik9yZXN0aXMgVHNha2lyaWRpc
yJ9.lKQ-MZZ_tBIpTvUpR0F3vNmrQGOBdgQn6mFBL621xeH3ugEsn7ah_8cqG
UEZoMpjsIOhFTOMaH_jbnDMv6HO3mk2on0VemjHp_NSOUH4URmMBL1WJnzFqV
1WLDBlMuSgVbpnxydiuRPPTsFoak8VMbmJdljtbhr4pXZ9mMEU2h0
</pre>

The specific account owns no Incoming Phone Numbers so an empty array is returned:

<pre>
[]
</pre>
