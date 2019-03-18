## Enable Zuul server
**build.gradle**
```gradle
dependencies {
    compile group: 'org.springframework.cloud', name: 'spring-cloud-starter-zuul', version: '1.4.4.RELEASE'
}
```

**application.yml**
```yml

server:
  port: 5555                                         # Port for Zuul server


eureka:                                              # Let Zuul server talk to Eureka server
  instance:
    preferIpAddress: true
  client:
    registerWithEureka: true
    fetchRegistry: true
    serviceUrl:
        defaultZone: http://localhost:8761/eureka/
```

**Application Bootstrap Class**
```java
@SpringBootApplication
@EnableZuulProxy                                  // Enables the service to be a Zuul server
public class ZuulServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ZuulServerApplication.class, args);
    }
}
```