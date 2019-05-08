## Description
The service discovery engine which could register and de-register services with a load balancer on the fly.

## Technique
- Spring Cloud
- Netflix Eureka

## Services/Servers need to register with Eureka server (See yellow lines):
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/whole_structure_eureka.png)
- Zuul Server
- Licensing Service
- Organization Service
- Special Routes Service
- Authentication Service

## Eureka Dashboard
You can use your web browser to check the detailed information about your Eureka server:
http://localhost:8761
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/Eureka-Portal.png)

## Available API Calls
| Method | URL | Description |
|---|---|---|
| **GET** | http://localhost:8761/eureka/apps | Display all the services registered with Eureka |
| **GET** | http://localhost:8761/eureka/apps/ORGANIZATIONSERVICE | Display the information of the organization service registered with Eureka (Note: App ID should be all upper case) |