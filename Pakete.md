###### Dauerwerbesendung (qwertzuiopü)

|Id|Package|Direction|
|---|---|---|
|0|Debug|`S <> C`|
|1|RSA|`S -> C`|
|2|AES|`S <- C`|
|3|Meta|`S <- C`|
|4|MetaResponse|`S -> C`|
|5|Register|`S <- C`|
|6|MemberLogin|`S <- C`|
|7|GuestLogin|`S <- C`|
|8|LoginResponse|`S -> C`|
|9|Input|`S <- C`|
|10|Message|`S -> C`|

- #### Debug: String

- #### RSA: Object

- #### AES: Object
  - aesKey: String (base64)
  - aesIV: String (base64)

- #### Meta: null

- #### MetaResponse: Object
  - name: String
  - guestsAllowed: bool
  - registrationAllowed: bool

- #### Register: Object
  - email: String
  - password: String (base64)

- #### MemberLogin: Object
  - email: String
  - password: String (base64)

- #### GuestLogin: Object
  - identity: Identity

- #### LoginResponse: Object
  - status: Int
  - identity: Identity

- #### Input: String

- #### Message
  - identity: Identity
  - message: String
  - messageType: String
  - timestamp: DateTime