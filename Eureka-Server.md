## Description
Service discovery engine which could register and de-register services with load balancer on the fly

## Technique
* Spring Netflix Eureka server.

## Available API Calls
| Method | URL | Description |
|---|---|---|
| GET | http://localhost:8761/eureka/apps | Display all the services registered with Eureka |
| GET | http://localhost:8761/eureka/apps/ORGANIZATIONSERVICE | Display the information of the organization service registered with Eureka |