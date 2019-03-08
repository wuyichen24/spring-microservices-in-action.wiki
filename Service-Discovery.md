## Overview
For building up service discovery eco-system, you need to do several things:
- [**Enable Eureka server**]()
- [**Register services to Eureka server**]()
- [**Call the registered service through Eureka server**]()
   - [By Spring DiscoveryClient with standard Spring RestTemplate]()
   - [By Ribbon-backed Spring RestTemplate]()
   - [By Netflix Feign via Ribbon]()

---

## Enable Eureka server

**build.gradle**
```gradle
dependencies {
    compile group: 'org.springframework.cloud', name: 'spring-cloud-starter-eureka-server', version: '1.4.4.RELEASE'
}
```

**application.yml**
```yml
server:
  port: 8761                             # Port for Eureka server

eureka:
  client:
    registerWithEureka: false            # Don't register with Eureka server
    fetchRegistry: false                 # Don't cache registry information locally
  server:
    waitTimeInMsWhenSyncEmpty: 5         # Initial time to wait before server takes requests
  serviceUrl:
    defaultZone: http://localhost:8761
```

**Application Bootstrap Class**
```java
@SpringBootApplication
@EnableEurekaServer                      // Enable Eureka server in the Spring service
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

---

## Register services to Eureka server

---

## Call the registered services through Eureka server
There are 3 ways to call the registered service:
- Spring DiscoveryClient with standard Spring RestTemplate
- Ribbon-backed Spring RestTemplate
- Netflix Feign via Ribbon