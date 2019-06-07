## Overview 
- [**Set up Zipkin server**]()
   - [Places for storing tracing data]()
   - [Basic setting (for storing in memory)]()
      - [Set dependencies]()
      - [Set application bootstrap class]()
   - [Setting for storing the tracing data into other places]()
      - [Store in MySQL]()
         - [Store in Cassandra]()
         - [Store in Elasticsearch]()
- [**Set up client service to send trace to Zipkin server**]()
   - [Ways for sending the tracing data to Zipkin server]()
   - [Basic setting (for sending by HTTP)]()
      - [Set dependencies]()
      - [Set configurtion]()
      - [Set percentage for transaction sampling]()
   - [Setting for sending trace by other ways]()
      - [Send by Kafka]()
      - [Send by RabbitMQ]()

----

## Set up Zipkin server
### Places for storing tracing data
There are several options for storing the collected tracing data:
- Store in memory (default)
- Store in MySQL database
- Store in Cassandra database
- Store in Elasticsearch

By default, Zipkin uses an in-memory data store for storing tracing data.

### Basic setting (for storing in memory)
#### Set dependencies

[**build.gradle**](https://github.com/wuyichen24/spring-microservices-in-action/blob/master/server/zipkin-server/build.gradle)
```gradle
dependencies {
    compile group: 'io.zipkin.java',  name: 'zipkin-server',            version: '1.30.0'
    compile group: 'io.zipkin.java',  name: 'zipkin-autoconfigure-ui',  version: '1.30.0'
}
```

