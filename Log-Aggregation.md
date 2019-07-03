## Overview
- [**Log aggregation basics**](#log-aggregation-basics)
- [**Send log to Splunk (Local)**](#send-log-to-splunk-local)
   - [Step 1: Set up a data input point](#step-1-set-up-a-data-input-point)
   - [Step 2: Set Spring application for sending the log to Splunk](#step-2-let-spring-application-send-the-log-to-splunk)
      - [Option 1: Use UDP traffic](#option-1-use-udp-traffic)
      - [Option 2: Use TCP traffic](#option-2-use-tcp-traffic)
   - [Step 3: Verification](#step-3-verification)
- [**Send log to Papertrail (Cloud)**](#send-log-to-papertrail)
- [**References**](#references)

---

## Log aggregation basics
There are 2 main log aggregation solutions:
- **Local**: Send log to the local log server.
- **Cloud**: Send log to the cloud log server.

## Send log to Splunk (Local)
### Step 1: Set up a data input point
#### Step 1.1: Login the Splunk web portal
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-login.png)

#### Step 1.2: Click "Add Data" under "Explore Splunk Enterprise" dashboard
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-home-page.png)

#### Step 1.3: Choose "Monitor" under "Or get data in with the following methods" section
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-add-data.png)

#### Step 1.4: Select Source
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-select-source.png)
- On the left side, select "TCP / UDP".
- For choosing TCP or UDP, if you want to send the log by syslog traffic, use "UDP". You can also send the log by TCP traffic for better transmission reliability.
- Set the port number.

#### Step 1.5: Input Settings
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-input-settings.png)
- **Source type**
   - Choose "Select".
   - Select Source Type: Choosing "Application" -> "catalina".
- **App context**
   - By default, you can choose "Search and Reporting (search)".
   - If you have created your own app, you can select the app you created.
- **Host**
   - Splunk can track the log sender by DNS (hostname) or IP (address).
- **Index**
   - Choose "Default".

#### Step 1.6: Review
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-review.png)

#### Step 1.7: Done
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-done.png)

### Step 2: Let Spring application send the log to Splunk
#### Option 1: Use UDP traffic
If you set the type of the data input point as "UDP" in Splunk, you need to change the `logback-spring.xml` file under the resources directory like this:

[**logback-spring.xml**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/server/smia-eureka-server/src/resources/logback-spring.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="SYSLOG" class="ch.qos.logback.classic.net.SyslogAppender">
        <syslogHost>127.0.0.1</syslogHost>                                      <!-- Splunk server is running in local  -->
        <facility>SYSLOG</facility>
        <port>50000</port>                                                      <!-- Use the port number when you set up the UDP data input point  -->
        <suffixPattern> [%thread] %logger %msg</suffixPattern>
    </appender>
    <root level="INFO">
        <appender-ref ref="SYSLOG" />
    </root>
</configuration>
```

#### Option 2: Use TCP traffic
(Need to add)

### Step 3: Verification
After you start the Spring application with the updated `logback-spring.xml`, you should see the log coming into the Splunk (with the app you chose).
![](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/readme/pics/splunk/splunk-log-search.png)

## Send log to Papertrail

---

## References
- [Spring: Spring Boot with SLF4J/Logback sending to syslog](https://fabianlee.org/2017/03/20/spring-spring-boot-with-slf4j-logback-sending-to-syslog/)
- [Enable logging to TCP inputs in your Java project](http://dev.splunk.com/view/splunk-logging-java/SP-CAAAE3R)