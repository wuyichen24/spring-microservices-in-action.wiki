## Overview
For protecting your services with Spring Security and OAuth2, you need to do several things
- [**Configure the authentication service**]()
   - [Set dependencies]()
   - [Change the application configuration]()
   - [Set the client application]()
   - [Set the client users]()
- [**Configure the protected service**]()

---

## Configure the authentication service
### Set dependencies

**build.gradle**
```gradle
dependencies {
    // Spring Security and OAuth2
    compile group: 'org.springframework.cloud',          name: 'spring-cloud-security'
    compile group: 'org.springframework.security.oauth', name: 'spring-security-oauth2',       version: '2.1.3.RELEASE'

    // For storing credentials and permissions in database
    compile group: 'org.springframework.boot',           name: 'spring-boot-starter-data-jpa', version: '1.5.0.RELEASE'
    compile group: 'org.springframework.boot',           name: 'spring-boot-autoconfigure',    version: '1.5.0.RELEASE'
    compile group: 'mysql',                              name: 'mysql-connector-java',         version: '5.1.38'
}
```

### Change the application configuration
After Spring Boot 1.5, the order of the OAuth2 resource filter has been changed. So you need to restore it to the original default value. Otherwise when you hit the URL: `http://localhost:8901/auth/user` to retrieve the user information, it will return a login page rather than the user information in JSON.

**application.yml**
```yml
security:
  oauth2: 
    resource:
      filter-order: 3
```