## Description
Authenticate the user credentials and issue an access token.

## Technique
- **Spring Cloud Security**
- **OAuth2**
- Spring Data JPA
- Netflix Eureka
- Netflix Hystrix

## Services/Servers protected by Autentication service:
- Organization Service

## Available API Calls
| Method | URL | Description |
|---|---|---|
| Post | http://localhost:8901/auth/oauth/token | Get an access token (by the application credential and the user credential) |
| Get | http://localhost:8901/auth/user | Retrieve the user information (by the access token) |

## Database Table(s)
- users
- user_roles
- user_orgs