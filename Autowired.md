* Autowired a field
   * If the type of the field is a concrete class, it will automatically inject the object of that class into that field directly, you don't have to implement the getters and the setters. For example:
   Concrete Class
   ```java
   @Component
   public class ServiceConfig{
       /* omit the implementation */
   }
   
   Use Autowired
   ```Java
   @Service
   public class LicenseService {
	   @Autowired
	   ServiceConfig config;
	   
	   /* omit other functions */
   }
   After using @Autowired, you can use the config field directly in the functions of the LicenseService class
   ```
   * If the type of the field is a interface, it will automatically inject the object of the concrete class which implements that interface.