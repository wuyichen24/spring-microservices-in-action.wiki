## Description
Authenticate the user credentials and issue an access token.

## Technique
- **Spring Cloud Security**
- **OAuth2**
- Spring Data JPA
- Netflix Eureka
- Netflix Hystrix

## Available API Calls
| Method | URL | Description |
|---|---|---|
| Post | http://localhost:8901/auth/oauth/token | Get an access token |

## Database Table(s)
- users
- user_roles
- user_orgs