## Description
Manage (query, add, update, delete) organization records.

## Technique
- Spring Data JPA
- Netflix Feign
- Netflix Eureka
- OAuth2


## Available API Calls

| Method | URL | Headers | Body | Description |
|---|---|---|---|---|
| GET | http://localhost:8060/v1/organizations/{orgId} | "Authorization"="Bearer {access_token}" |  | Query a organization by the organization ID. |
| PUT | http://localhost:8060/v1/organizations/{orgId} | "Content-Type"="application/json", "Authorization"="Bearer {access_token}" | (Organization in JSON) | Update a organization by the organization ID. |
| POST | http://localhost:8060/v1/organizations/{orgId} | "Content-Type"="application/json", "Authorization"="Bearer {access_token}" | (Organization in JSON) | Add a new organization. |
| DELETE | http://localhost:8060/v1/organizations/{orgId} | "Authorization"="Bearer {access_token}" |  | Delete a organization by the organization ID. |

## Database Table(s)
- organizations