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
|8|Input|`S <- C`|
|9|Message|`S -> C`|

#### InputPackage
- input: String

#### MessagePackage
- identity: Identity
- message: String
- messageType: String
- timestamp: DateTime