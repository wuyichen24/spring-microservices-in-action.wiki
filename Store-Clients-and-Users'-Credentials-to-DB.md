## Overview
For clients and users' credentials, you can store them into memory or database. It is better to store in a database rather than hard-coded in code. If you want to add a new client after starting the authentication service, you can insert a new record to the database rather than changing the code.

- [**Create DB schema**]()
   - [For clients]()
   - [For users]()
- [**Configure Spring to validate credentials with DB**]()
- [**Encode password**]()

## Create DB schema
You need to create tables for storing clients' details and users' details to the database.

### For clients
For storing clients' details, you need to create the following tables:
- oauth_client_details

You need to create the [`schema.sql`](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/service/authentication-service/src/resources/schema.sql) into the resources directory.

**schema.sql**
```sql
DROP TABLE IF EXISTS oauth_client_details;

CREATE TABLE oauth_client_details (
  client_id                VARCHAR(256) PRIMARY KEY,  -- the id of the client
  resource_ids             VARCHAR(256),
  client_secret            VARCHAR(256),              -- the password of the client
  scope                    VARCHAR(256),              -- the types of the client can get the access token from the service, separated by comma (,)
  authorized_grant_types   VARCHAR(256),              -- the list of the authorization grant types, separated by comma (,)
  web_server_redirect_uri  VARCHAR(256),
  authorities              VARCHAR(256),              -- the list of roles for the client
  access_token_validity    INTEGER,                   -- the expiry of an access token
  refresh_token_validity   INTEGER,                   -- the expiry of a refresh token
  additional_information   VARCHAR(4096),
  autoapprove              VARCHAR(256)              
);
```

### For users