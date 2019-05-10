## Overview

For integrating microservices with Redis, you need to do several things:
- [**Install Redis**]()
- [**Set dependencies**]()
- [**Set configuration**]()
- [**Build connection**]()
- [**Define and implement basic operations with Redis**]()

## Install Redis
Redis is an in-memory data structure project implementing a distributed, in-memory key-value database with optional durability.
- [Install Redis](https://github.com/wuyichen24/spring-microservices-in-action/wiki/Getting-Started#install-redis)

## Set dependencies

[**build.gradle**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/service/licensing-service/build.gradle)
```gradle
dependencies {
    compile group: 'org.springframework.data', name: 'spring-data-redis', version: '1.8.4.RELEASE'
    compile group: 'redis.clients',            name: 'jedis',             version: '2.9.0'
    compile group: 'org.apache.commons',       name: 'commons-pool2',     version: '2.4.3'
}
```

## Set configuration
You need to add the configuration parameters for connecting Redis. Currently, the configuration of services/server has been centralized into the config server. So you need to add 2 more parameters into the configuration YAML file of the target service which needs to integrate with Redis.

[**licensingservice.yml**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/server/config-server/src/resources/config/licensingservice/licensingservice.yml)
```yaml
# Omit other parameters

redis.server: "127.0.0.1"
redis.port: "6379"
```

Also, you need to change the corresponding config class for loading those 2 new parameters into the service.

[**ServiceConfig.java**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/service/licensing-service/src/java/com/thoughtmechanix/licenses/config/ServiceConfig.java)
```java
@Component
public class ServiceConfig{
    // Omit other fields and methods

    @Value("${redis.server}")
    private String redisServer="";

    @Value("${redis.port}")
    private String redisPort="";
	
    public String getRedisServer(){
        return redisServer;
    }

    public Integer getRedisPort(){
        return new Integer(redisPort).intValue();
    }
}
```

## Build connection
You need to add 2 bean methods in the application bootstrap class for build the connection with Redis.

[**Application.java**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/service/licensing-service/src/java/com/thoughtmechanix/licenses/Application.java)
```java
@SpringBootApplication
@RefreshScope
public class Application {
    private ServiceConfig serviceConfig;
	
    @Bean
    public JedisConnectionFactory jedisConnectionFactory() {                    // Build the connection to Redis server
        JedisConnectionFactory jedisConnFactory = new JedisConnectionFactory();
        jedisConnFactory.setHostName(serviceConfig.getRedisServer());
        jedisConnFactory.setPort(serviceConfig.getRedisPort());
        return jedisConnFactory;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate() {                      // Create a RedisTemplate object for executing operations with Redis
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(jedisConnectionFactory());
        return template;
    }
	
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```


