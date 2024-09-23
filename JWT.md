## JSON Web Tokens

**Authentication** is a process to authenticate a user, that is, to verify that someone is who they say they are.
**Authorization** is about determining a user's level of access and then granting access based on that level.

Traditional Authentication

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*Hg1gUTXN5E3Nrku0jWCRow.png)

JWT Authentication

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*PDry-Wb8JRquwnikIbJOJQ.png)

Advantages of JWT

- no server-side storage
- can work across different servers

JWT components

- base64-encoded header (hashing alg, etc)
- base64-encoded payload
- signature (encrypted using the secret key, the base64 header, and the base64 payload)

Signature verified by re-computing it and checking a match on the given signature