## Description
Issue and validate access tokens.

## Technique
- **Spring Cloud Security**
- **OAuth2**
- Spring Data JPA
- Netflix Eureka
- Netflix Hystrix

## Services/Servers protected by Autentication service:
- Organization Service

## Available API Calls
| No. | Method | URL | Description |
|---|---|---|---|
| **AS1** | POST | http://localhost:8901/auth/oauth/token | Get an access token (by the application credential and the user credential) |
| **AS2** | GET | http://localhost:8901/auth/user | Retrieve the user information (by the access token) |

## Database Table(s)
- oauth_client_details
- users
- authorities
- user_orgs