- [**Logging Framework**]()
- [**Default Configuration for logging**]()
- [**Modify application configuration**]()
- [**Output log to different destination**]()
   - [Output to console]()
   - [Output to log file]()
   - [Output to syslog endpoint]()
   
---

## Logging Framework
Spring Boot (starter) uses [Logback](https://logback.qos.ch/) by default and it also supports 
- [Java Util Logging](https://docs.oracle.com/javase/8/docs/api//java/util/logging/package-summary.html)
- [Commons Logging](https://logging.apache.org/log4j/2.x/)
- [Log4J](https://logging.apache.org/log4j/2.x/)
- [SLF4J](https://www.slf4j.org/)

## Default Configuration for logging
| Aspect | Default | Other Possibles Options |
|---|---|---|
| Log Framework | Logback | Java Util Logging, Commons Logging, Log4J, SLF4J |
| Log Level | INFO | ERROR, WARN, INFO, DEBUG, TRACE |
| Log Output | output to console only | output to file, output to syslog endpoint and so forth |

## Modify application configuration

## Output log to different destinations