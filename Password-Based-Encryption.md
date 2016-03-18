### When is PBE used?
Password based encryption will be used to store a user's private data that server does not need to access internally. This data should only be used when initiated with a user request, and should always require user's pass phrase for retrieval/access.

> Storing credit cards information with PBE only makes sense if each and every transaction is user initiated _(so cannot perform recurring billing using stored credit card information, for e.g.)_, and this where Paypal's [Subscription billing plans](https://developer.paypal.com/docs/api/#billing-plans-and-agreements) may be used to generate a separate billing plan resource ID, which can be stored with server side encryption and managed by server internally.

### How is PBE used?

#### PBE Initialization
When a user is on-boarded in an org, we'll create a new PBE defintion for the user consisting of following information:
* PBE generator algorithm
* Encryption algorithm
* a secured random salt
* key derivation count
* key size
* (optional) cipher initialization vector

> Reason we need this PBE definition is so that PBE keys can be regenerated as needed with user's passphrase, without having to store the passphrase in the key vault.

Above information will be specific to a user/org, and MUST be used for securely storing any sensitive and private user data by the applications registered for the project.

#### PBE Usage
IDP service will act as key vault on Integratingfactor.com platform. API's will be published for applications to request PBE keys from IDP for runtime usage.

Applications are responsible for proper usage and disposal of PBE keys. Any compromise on application side due to negligence in PBE key handling should limit the attack vector to applications associated with their project. Any other projects will not get impacted with PBE compromise on a specific project.

### Sample PBE flow
Following illustration shows a sample flow on how PBE keys are used (and disposed):
![PBE usage](https://raw.githubusercontent.com/Integratingfactor/faq/master/crypto/images/PBE-IDP-Usage.jpeg)