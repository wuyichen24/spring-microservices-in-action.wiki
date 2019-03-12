## Overview
For improving resiliency, you need to utilize Netflix Hystrix and finish following steps:
- [**Set up Hystrix in Application Level**]()
- [**Implement Different Resiliency Patterns**]()
    - [Circuit Breaker]()
    - [Fallback Processing]()
    - [Bulkheads]()

---

## Set up Hystrix in Application Level
Before implementing resiliency patterns, you need to enable Hystrix in application level.
**build.gradle**
```gradle
dependencies {
    compile group: 'org.springframework.cloud',  name: 'spring-cloud-starter-hystrix',  version: '1.4.4.RELEASE'
    compile group: 'com.netflix.hystrix',        name: 'hystrix-javanica',              version: '1.5.9'
}
```

**Application Bootstrap Class**
```java
@SpringBootApplication
@EnableCircuitBreaker        // Enable Hystrix for your service
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

---

## Implement Different Resiliency Patterns
