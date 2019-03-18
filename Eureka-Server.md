## Description
The service discovery engine which could register and de-register services with load balancer on the fly

## Technique
* Spring Cloud and Netflix Eureka.

## Eureka Dashboard
You can use your web browser to check the detailed information about your Eureka server:
http://localhost:8761

## Available API Calls
| Method | URL | Description |
|---|---|---|
| GET | http://localhost:8761/eureka/apps | Display all the services registered with Eureka |
| GET | http://localhost:8761/eureka/apps/ORGANIZATIONSERVICE | Display the information of the organization service registered with Eureka (Note: App ID should be all upper case) |