**`Alastria EPIC will mimic, where possible, Alastria ID User Stories`**

# 1. Alastria ID Creation Flows

## US-1.2 Alastria ID Creation *DEPRECATED FOR USERS*

Alastria EPIC no longer needs to create an "Alastria ID" for the user, all the identity related information will be held in the user wallet.

Entitys still need to register their public keys. *TDB* as new procedures, structures and smarcontracts have to be used.

### AE - US-1.2.1 - User Wallet Creation

This diagram illustrates the steps followed in the sample code to create a user wallet.

![AE - US-1.2.1 User Wallet Creation](https://github.com/alastria/AlastriaEPIC/blob/main/docs/diagrams/AE%20-%20US-1.2.1%20-%20User%20Wallet%20Creation.png)

[Source IMG](https://github.com/alastria/AlastriaEPIC/blob/main/docs/diagrams/AE%20-%20US-1.2.1%20-%20User%20Wallet%20Creation.png)



FROM HERE JUST OLD CONTENT, NOT EPIC

## US-1.3 Legacy Onboarding with Alastria ID
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-1.3%20Legacy%20Onboarding%20with%20Alastria%20ID.png)
It uses no artifacts
## US-1.4 Alastria ID & Legacy ID Linking
### US-1.4.1 Alastria ID & Legacy ID Linking
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-1.4.1%20Alastria%20ID%20%26%20Legacy%20ID%20Linking.png)
Used artifact is Alastria Token
### US-1.4.2 Legacy ID & Alastria ID Linking
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-1.4.2%20%20Legacy%20ID%20%26%20Alastria%20IDLinking.png)
# 2. Alastria ID Regular Use Flows
## US-2.1 Alastria ID Authentication

### US-2.1.1 Alastria ID Authentication
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.1.1%20Alastria%20ID%20Authentication.png)

Used artifact are Alastria Token and Alastria Session
## US-2-2 Credentials

Credentials status transitions ![](https://github.com/alastria/alastria-identity/blob/master/docs/img/Credentials_Presentations.drawio-Credentials.png)

[Credentials transitions source](https://github.com/alastria/alastria-identity/blob/master/docs/diagrams/Credentials_Presentations.drawio.xml)

### US-2.2.1 Credential Issuance
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.1%20Credential%20Issuance.png)

It uses no artifacts
### US-2.2.2 Credential Revocation
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.2%20Credential%20Revocation.png)

It uses no artifacts
### US-2.2.3 Credential Query Status
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.3%20Credential%20Query%20Status.png)
It uses no artifacts
### US-2.2.4 Expiring Credential
_Out of MVP Scope_
### US-2.2.5 Credential Request
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.5%20%20Alastria%20ID%20Credential%20Request.png)
_Out of MVP Scope_
## US-2-3 Presentations

Presentations status transitions ![](https://github.com/alastria/alastria-identity/blob/master/docs/img/Credentials_Presentations.drawio-Presentations.png)

[Presentations transitions source](https://github.com/alastria/alastria-identity/blob/master/docs/diagrams/Credentials_Presentations.drawio.xml)

### US-2.3.1.1 Presentation Request
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.1%20Presentation%20Request.png)

### US-2.3.1.2 Present Presentation
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.2%20Present%20Presentation.png)


It uses no artifacts
### US-2.3.2 Withdraw Presentation
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.2%20Withdraw%20Presentation.png)

It uses no artifacts
### US-2.3.3 Presentation Query Status
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.3%20Presentation%20Query%20Status.png)

It uses no artifacts
### US-2.3.4 Expiring Presentation
_Out of MVP Scope_
# 3. Alastria ID recovery Flows
### US-3.1 Identity Recovery
[UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-3.1%20Alastria%20ID%20Identity%20Recovery.png) Uses AIR (Alastria Identity Recovery) artifact
# 4. Alastria ID end of life Flows
_Out of MVP Scope_

# 5. Subprocedures

## 5.1 TinyURL Subprocedure

A TinyURL will be used in those scenarios where the JWT token would be too big to show as a QR code / deeplink. In Alastria this corresponds to the following user stories:

* [2.2.1 Credential Issuance](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.2.1%20Credential%20Issuance.png)

* [2.3.1.1 Presentation Request](https://github.com/alastria/alastria-identity/blob/master/docs/img/US-2.3.1.1%20Presentation%20Request.png)

In these cases, the wallet will receive an _Alastria Token (AT)_ from the entity. Once the wallet has verified the AT, it will need to sign and send an Alastria Session (AS) to the specific entity’s endpoint defined by the **CBU parameter inside** the AT. 

Once the entity verifies and validates the AS, it will send the wallet a JSON with the required credentials or presentation request.

([Link to the UML diagram](https://github.com/alastria/alastria-identity/blob/master/docs/diagrams/alastria_tiny_url_v1.png))
![alastria_tiny_url_v1](https://user-images.githubusercontent.com/55946462/158570392-7f3c1ebd-1d08-4596-9f7c-8dbc29bb8687.png)

The JSON response schema sent by the entity depends on the user story:

* 2.2.1 Credential Issuance:

```javascript
 {
    "verifiableCredential":[
       "eyJ0eXAgs...",
       "eyJ2c3Rga...",
       (…)
    ]
 }
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The JSON contains a list of verifiableCredentials. This is defined in [**3.4 Multiple Credentials**](https://github.com/alastria/alastria-identity/wiki/Alastria-DID-Method-Specification/e5c7328b82e566fed6818cfd42ed5d37f6a5a201#34-multiple-credentials)

* 2.3.1.1 Presentation Request:

```javascript
{
   “presentationRequest":[
      "eyJ0eXA...",
      (…)
    ]
}
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The JSON contains the JWT with the presentation request.