_From the Alastria Architecture meeting_
[2023-01-28 Alastria ID architecture meeting](https://alastria.atlassian.net/wiki/spaces/ALASTRIAID/pages/599031809/2023-01-18+Meeting+notes+Arquitectura+-+Presencial+Hibrida)

**Note 2023-11-07**
The object registry is a hash -> status registry, this simple mapping works but has a design flaw: if the status registry is optional anyone that has access to the object could calculate the hash and therefore could register the status, without beign the issuer of the subject.
In order to avoid this the register function should take as input a signature of the object, from the signature extract the address, so only the signer is able to register the status and then from the signature calculate the hash to register the status. THIS NEEDS A REVIEW AND DESIGN.


## There will be a single object status registry
This registry may hold any object status: this includes but not limited to Credentials, Presentations, DIDs and Public Keys.
* Objects are represented by its hash.
* The list of statuses is:
    * Valid
    * Ask Owner. This status may have different meaning for each object, owner and use case. Further off-chain query should be done to the object owner.
    * Revoked
* Transitions
    * From **Valid** to **Ask Owner**
    * From **Valid** to **Revoked**
    * From **Ask Owner** to **Valid**
    * From **Ask Owner** to **Revoked**
    * No transitions from **Revoked**

Previous _Alastria ID_ statuses mapping:
* Credentials:
    * **Valid** -> **Valid**
    * **Ask Issuer** -> **Ask Owner**
    * **Revoked** -> **Revoked**
    * **Deleted by subject** -> **Revoked**
* Presentations:
    * **Valid** -> **Valid**
    * **Ask Deletion** -> **Revoked**
    * **Received** -> **Valid**
    * **Deleted Confirmation** -> **Revoked**
* DIDs / Public Keys:
    * **Valid** -> **Valid**
    * **Ask Owner** -> new status
    * **Revoked** -> **Revoked**

### Aligment with ARF statuses
eIDAS ARF defines 4 different attestation statuses: Issued, Valid, Revoked, Expired. In order to align ARF's attestation statuses with Alastria EPIC there will be these considerations:
* Alastria EPIC model manages two different hashes per object, the Issuer/Subject hash for Credentials and the Subject/Service Provider for the Presentations. Other objects like Public Keys will have a single hash recorded by the owner.

* Issued:
    * When the credential hash by the issuer has status **Valid** or **Ask Owner** AND
    * credential hash by the subject is **Valid** or **Ask Owner** AND
    * the current date is before the "nbf" attribute. 
* Valid:
    * When the credential hash by the issuer has status **Valid** or **Ask Owner** AND
    * credential hash by the subject is **Valid** or **Ask Owner** AND
    * the current date is after "nbf" and before "exp" attribute.
* Revoked:
    * When the credential hash by the issuer has status **Revoked** AND
    * credential hash by the subject is **Revoked**.
* Expired:
    * When the credential hash by the issuer has status **Valid** or **Ask Owner** AND
    * credential hash by the subject is **Valid** or **Ask Owner** AND
    * the current date is before the "nbf" attribute AND
    * the current date is after "exp" attribute.


## Hashing algorithm registry
Auxiliary to the object status registry there should be a Hashing algorithm registry. This registry will hold:
* **Object type** (Credential, Presentation, DID, PublicKey, etc)
* **Algorithm** Hashing algorithm for that object type
* **Use start date** the date when the listed algorithm is the recommended


## _Recommended hash_ algorithm tag
Objects should include a _recommended hash_ algorithm within the object, if possible, that informs the hashing algorithm for the object in order to use the Object Registry.
* Pending: Does W3C standard allow DIDs to have extra fields. A DID typically follows the form:
    * did:did-method:did-method-specific-identifier
    * Suggestion is to extend: did:did-method:did-method-specific-identifier:hashing-algorithm

## Checking object status
In order to check the object status the procedure is:
1. Search the object for the _recommended hash_ tag
    1. Note the algorithm
1. If there is no _recommended hash_ tag search the _Hash algorithm registry_ for the latest recommended algorithm
    1. Note the algorithm
1. Calculate the hash of the object with noted algorithm
1. Check the pair _object type_, _hash_ in the _Object status_ registry
1. If there is no object status search _Hash algorithm registry_ for the recommended algorithm at object creation time
    1. Repeat the check in the _Object status_ registry
1. If all the queries to _Object status_ registry are negative assume the status is **Valid**



