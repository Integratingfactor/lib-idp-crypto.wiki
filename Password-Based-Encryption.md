### When is PBE used?
Password based encryption will be used to store a user's private data that server does not need to access internally. This data should only be used when initiated with a user request, and should always require user's pass phrase for retrieval/access.

> Storing credit cards information with PBE only makes sense if each and every transaction is user initiated _(so cannot perform recurring billing using stored credit card information, for e.g., and this where Paypal's [Subscription billing plans](https://developer.paypal.com/docs/api/#billing-plans-and-agreements) may be used to generate a separate billing plan resource ID, which can be stored with server side encryption for server use)_

### How is PBE used?
![PBE usage](https://raw.githubusercontent.com/Integratingfactor/faq/master/crypto/images/PBE-IDP-Usage.jpeg)