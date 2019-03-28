## Autowired a Field
### Field is a concrete class
If the type of the field is a concrete class, `@Autowired` annotation will automatically inject the object of that class into that field directly, you don't have to implement the getters and the setters. For example:

**Concrete Class**
```java
@Component
public class ServiceConfig{
    /* omit the implementation */
}
```
   
**Class uses `@Autowired`**
```java
@Service
public class LicenseService {
    @Autowired
    ServiceConfig config;
	   
    /* omit other functions */
}   
```
After using `@Autowired`, you can use the config field directly in the functions of the `LicenseService` class.

### Field is an interface
If the type of the field is an interface, it will automatically inject the object of the concrete class which implements that interface. For example:

**Interface**
```java
public interface OrganizationRedisRepository {
    /* define methods */
}
```

**Concrete Class**
```java
@Repository
public class OrganizationRedisRepositoryImpl implements OrganizationRedisRepository {
    /* implements methods */
}
```

**Class uses `@Autowired`**
```java
@Component
public class OrganizationRestTemplateClient {
    @Autowired
    OrganizationRedisRepository orgRedisRepo;

    /* omit other functions */
}
```
After using `@Autowired`, the dependency injection of orgRedisRepo field will be finished automatically and it will map to the `OrganizationRedisRepositoryImpl` class.

## Autowired a Setter
(Need to add)

## Autowired a Constructor
(Need to add)

## References
* [Guide to Spring @Autowired](https://www.baeldung.com/spring-autowire)