## Overview
JSON Web Token (JWT) is a JSON-based open standard (RFC 7519) for creating access tokens. There are some facts about JWT:
- Encoded into Base64.
- Authorized entity can decrypt a JWT to JSON.
- JWT allows you to add custom fields into JSON.

For changing your authentication eco-system to use JWT token, you need to do several things:
- [**Configure the authentication service**]()
   - [Set dependencies]()
   - [Add signing key]()
   - [Define the logic of creating, signing and translating JWT token]()
   - [Hook the authentication service with the logic of JWT token]()
   - [Generate the access token]()
- [**Configure the protected service**]()
   - [Set dependencies]()
   - [Add the logic of creating, signing and translating JWT token]()