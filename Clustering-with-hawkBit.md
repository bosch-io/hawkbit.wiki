This guide provides details on how to change _hawkBit_ to enable clustering. Thus, it will be possible to run multiply instances of _hawkBit_. To enable clustering you will need [Spring Cloud Bus](https://cloud.spring.io/spring-cloud-bus/) and [Redis](http://redis.io/). The Spring Cloud Bus and necessary beans are provided with the example project [hawkbit-example-redis](https://github.com/eclipse/hawkbit/tree/master/examples/hawkbit-example-redis). Nevertheless, you will need are running Redis server. 
The following figure gives an overview of how these components work together. 

[[images/hawkBitClustering.png]]

To enable clustering for _hawkBit_ some steps have to be taken. 
# Prerequisites
You have to have a running [Redis](http://redis.io/) server. 

# Steps
## Uncomment the spring cloud bus property
Go to …\hawkbit\examples\hawkbit-example-app\src\main\resources\application.properties and uncomment the cloud Bus property.
```
#Cloud Bus
spring.cloud.bus.enabled=true
```
## Uncomment the hawkbit-example-redis dependency in the example app
Go to …\hawkbit\examples\hawkbit-example-app\pom.xml and uncomment the hawkbit-example-redis dependency. 
```
<!-- Add dependency to use Redis -->
<dependency>
  <groupId>org.eclipse.hawkbit</groupId>
  <artifactId>hawkbit-example-redis</artifactId>
  <version>${project.version}</version>
</dependency>
```

Now your ready to run _hawkBit_ with multiply instances. 

