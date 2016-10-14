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

## Caching of download IDs

