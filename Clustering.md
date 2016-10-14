_hawkBit_ is able to run in a cluster with some constraints. This guide provide insights in the basic concepts and how to setup your own cluster. 

# Big picture 

[[images/overall_cluster.png]]

# Events

Communication between nodes is based on [Spring Cloud Bus](https://cloud.spring.io/spring-cloud-bus/) backed by RabbitMQ. Every node gets his own queue for cluster events, the payload is JSON.
If an event is thrown locally at one node, it will be automatically delivered to all other available nodes:

# Caching

Every node is maintaining its own caches indipendent from other nodes. So there is no globally shared/synchronized cache instance within the cluster. In order to keep nodes in sync a TTL (time to live) is set for all caches to ensure that after some time the cache is refreshed from the database.

# Schedulers


# Known constrains

## UI sessions
As of today _hawkBit_ isn't storing user sessions in a shared, clusterwide cache. Session is only bound to the node where the login took place. If this node is going down for whatever reason, the session is lost and the user is forced to login again. 
In case that's not an option, you can help yoursef by introducing a shared session cache based on e.g. Redis.
Furthermore _hawkBit_ isn't supporting session stickiness out of the box either. However most of the well known load balancers out there can solve this issue.

## Caching of download IDs

## DoS filter
