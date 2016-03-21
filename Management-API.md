# Management API

## Overview
The Management API is a RESTful API that enables to perform Create/Read/Update/Delete operations for provisioning targets (i.e. devices) and repository content (i.e. software). Based on the Management API you can manage and monitor software update operations via HTTP/HTTPS. The Management API supports Json payload with Hypermedia as well as filtering, sorting and paging. Furthermore the Management API provides permission based access control and standard roles as well as custom role creation.  

The API is protected and needs authentication and authorization based on the security concept.

## API Version

_hawkBit_ provides an consistent Management API interface that guarantees backwards compatibility for future releases by version control.

The current version of the Management API is `version 1 (v1)` with the URI http://sp.apps.bosch-iot-cloud.com/rest/v1/

## API Resources

Supported HTTP-methods are:

- GET
- POST
- PUT
- DELETE

Available Management APIs resources are:

* [Targets](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/targets-api-guide.html)
* [Distributionsets](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/distributionsets-api-guide.html)
* [Distributionsettypes](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/distributionsettypes-api-guide.html)
* [Softwaremodules](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/softwaremodules-api-guide.html)
* [Softwaremoduletypes](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/softwaremoduletypes-api-guide.html)
* [Target Tag](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/targettag-api-guide.html)
* [Distributionset Tag](http://sp.apps.bosch-iot-cloud.com/documentation/rest-api/distributionsettag-api-guide.html)
* [Rollouts](http://sp.apps.bosch-iot-cloud.com/documentation/developerguide/apispecifications/managementapi/rollouts.html)


## Query parameter

For filtering, sorting and paging as well as using the Feed Item Query Language (FIQL) see chapter: [Query Parameters](managementapi/queryparameters.html)


## Headers

For all request an `Authorization` header has to be set.

* Username: `Tenant\username`
* Password: `password`

Also have a look to the [Security](../../general/security.html) chapter.

In addition, for POST and PUT requests the `Content-Type` header has to be set. Accepted content-types are.

* `application/json`
* `application/hal+json`

## Request Body

Besides the relevant data (name, description, createdBy etc.) of a resource entity, a resource entity also has URIs (`_links`) to linked resources entities.

A distributionset entity may have for example URIs to artifacts, softwaremodules, softwaremoduletypes and metadata.


```json
"_links": {
    "artifacts": {
        "href": "https://sp.apps.bosch-iot-cloud.com/rest/v1/softwaremodules/83/artifacts"
    },
    "self": {
        "href": "https://sp.apps.bosch-iot-cloud.com/rest/v1/softwaremodules/83"
    },
    "type": {
        "href": "https://sp.apps.bosch-iot-cloud.com/rest/v1/softwaremoduletypes/43"
    },
    "metadata": {
        "href": "https://sp.apps.bosch-iot-cloud.com/rest/v1/softwaremodules/83/metadata?offset=0&limit=50"
    }
```
