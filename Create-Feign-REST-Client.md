# Overview

All hawkbit-update-server REST APIs([Mgmt API](https://github.com/eclipse/hawkbit/wiki/Management-API), [DDI API](https://github.com/eclipse/hawkbit/wiki/Direct-Device-Integration-API)) based on [Netflix-Feign](https://github.com/Netflix/feign). The hawkbit-update-server provides interfaces for the http communication.  

# Create feign client
For the communication with the hawkbit-update-server you can create easily a feign client. What you just need is to set a property and a handfull beans.
You can find a small example Application here [TODO Link].

You have to set the property 'hawkbit.url' where hawkbit-update-server is running. 
Additional you have to import the FeignClientsConfiguration [TODO Link], which register all necessary beans.
If you would like to communicate over the [Mgmt API](https://github.com/eclipse/hawkbit/wiki/Management-API), you will need a authentifaction inttrceptor e.g. a BasicAuthRequestInterceptor.

After this steps you can create your own feign client based on Spring-Boot. All prvoided interfaces (TODO Api Projekte verlinken) can be injected.
