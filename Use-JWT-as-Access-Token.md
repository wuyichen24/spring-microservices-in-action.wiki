## Overview
JSON Web Token (JWT) is a JSON-based open standard (RFC 7519) for creating access tokens. There are some facts about JWT:
- Encoded into Base64.
- The authorized entity can decrypt a JWT to JSON.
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

---

## Configure the authentication service
### Set dependencies
Besides the Spring Security library and the OAuth2 library, the Spring Security JWT library needs to be added.

**build.gradle**
```gradle
dependencies {
    // Spring Security and OAuth2
    compile group: 'org.springframework.cloud',          name: 'spring-cloud-security'
    compile group: 'org.springframework.security.oauth', name: 'spring-security-oauth2',       version: '2.1.3.RELEASE'
	
    // Spring Security JWT
    compile group: 'org.springframework.security',       name: 'spring-security-jwt',          version: '1.0.0.RELEASE'

    // For storing credentials and roles in database
    compile group: 'org.springframework.boot',           name: 'spring-boot-starter-data-jpa', version: '1.5.0.RELEASE'
    compile group: 'org.springframework.boot',           name: 'spring-boot-autoconfigure',    version: '1.5.0.RELEASE'
    compile group: 'mysql',                              name: 'mysql-connector-java',         version: '5.1.38'
}
```

### Add signing key
Like encrypting passwords in the config server, you need set up a symmetric encryption key by adding `signing.key` into the configuration of the authentication service.
You can either add it to the local `application.yml` file or the remote `authenticationservice.yml` file if you moved the configuration into the config server.

**application.yml**
```yml
signing:
  key: 345345fsdfsf5345
```

**authenticationservice.yml**
```yml
signing.key: "345345fsdfsf5345"
```