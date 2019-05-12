## Architecture

## Data Model
- There are 2 types of records:
   - License
   - Organization
- One or multiple licenses can belong to one organization.

## Application Logic
### Licensing Service
- When a client makes a call to the licensing service for getting a license record associated with the organization record:
   - If the client type is "**feign**", the licensing service will make a call to organization service for retrieving the organization record directly.
   - If the client type is "**discovery**", the licensing service will make a call to organization service for retrieving the organization record directly.
   - If the client type is "**rest**":
      - Check Redis to see the matched organization record already cached or not:
         - If it cached, retrieve the matched record from Redis directly.
         - If it is not cached:
            - Make a call to the organization service to retrieve the matched organization record.
            - Cache the matched organization record into Redis.