# Overview

All hawkbit-update-server REST APIs ([Mgmt API](https://github.com/eclipse/hawkbit/wiki/Management-API), [DDI API](https://github.com/eclipse/hawkbit/wiki/Direct-Device-Integration-API)) based on [Netflix-Feign](https://github.com/Netflix/feign). The hawkbit examples provides client interfaces for the http communication.  

# Example Feign Client
You can find a small example Application here [TODO Link].
If you would like to communicate with the hawkbit-update-server, you can create easily your own feign client. 
What you just need is to set a property and register a handfull beans. The feign client ddi resources are here [TODO link] and the mgmt client resouces are here [TODO link].
After the follow steps you can create your own feign client based on Spring-Boot. All provided interfaces can be injected.

## Property
You have to set the property `hawkbit.url` where hawkbit-update-server is running. The default is `localhost:8080`.

## Configuration
Additional you have to import the FeignClientsConfiguration [TODO Link], which register all necessary beans.
If you would like to communicate over the [Mgmt API](https://github.com/eclipse/hawkbit/wiki/Management-API), you will need a authentifaction inttrceptor e.g. a BasicAuthRequestInterceptor.


