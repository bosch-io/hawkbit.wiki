Currently the bodies of the messages based on JSON. The DMF API provides java classes which allows that the message body can be deserialized at runtime into a java object. Also can the java classes be used to serialize java objects into JSON bodies to send a message to _hawkBit_.

## Basics

There are three basic concepts of AMQP:

- Exchanges - what you publish to.
- Queues - what you consume from.
- Bindings - configuration that maps an exchange to a queue.

**Queues** are just a place for receiving messages.  
Bindings determine how messages get put in this place
Queues can also be bound to multiple exchanges.  

**Exchanges** are just publish messages.
The user decide who can produce on an exchange and who can create bindings on that exchange for delivery to a specific queue.

For the communication _hawkBit_ will create all necessaries queues, exchanges and the bindings for the user.
So the start is easily to communicate with _hawkBit_. The exchange name to sending a message is **dmf.exchange**.
The queue name to receive a message is **sp_direct_queue**. The _hawkBit_ answer (if no reply to header is set) to the **sp.direct.exchange** which is bind to the **sp_direct_queue**.

The user can set a reply to header (see chapter below), to change the default sender exchange.

In the following chapter the message body, header and properties are described.

Note: the DMF protocol was in its design intended to be open for other non update use cases (e.g. by [Eclipse Hono](https://github.com/eclipse/hono). As a result DMF uses the term **thing** and not **target** but they are actually synonyms in this case.

## Message send to _hawkBit_
All message have to be send to the exchange **dmf.exchange**.

### Message to register a thing

| Message Header                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| type          | Type of the message              | Fixed string "THING_CREATED "       | true
| thingId       | The ID of the registered thing   | String                              | true
| sender        | Name of the message sender       | String                              | false
| tenant        | The tenant this thing belongs to | String                              | false


| Message Properties                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| content_type                 | The content type of the payload  | String                              | true
| reply_to                     | Exchange to reply to. The default is sp.direct.exchange which is bind to the sp_direct_queue             | String                              | false

**Example Header**

| Headers                               | MessageProperties               |                                                              
|---------------------------------------|---------------------------------|
| type=THING\_CREATED <br /> tenant=tenant123 <br /> thingId=abc  <br /> sender=Lwm2m   | content\_type=application/json <br /> reply_to (optional) =sp.connector.replyTo  


### Message to send an action status event to _hawkBit_

The Java representation is ActionUpdateStatus:

| Header                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|--------------
| type          | Type of the message              | Fixed string "EVENT"                | true
| topic         | Topic to handle events different | Fixed string "UPDATE_ACTION_STATUS" | true
| tenant        | The tenant this thing belongs to | String                              | false

| Message Properties                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| content_type                 | The content type of the payload  | String                              | true

Payload Template

```json
{
"actionId": long,
"softwareModuleId": long,
"actionStatus":"String",
"message":["String"]
}
```
Possible actionStatus

| Header          | Description                        |                                                
|-----------------|------------------------------------|
| DOWNLOAD        | device is downloading               |
| RETRIEVED       | device management service has retrieved something          |
| RUNNING         | Update is running                  |
| FINISHED        | Update process finished successful |
| ERROR           | Error during update process        |
| WARNING         | Warning during update process      |
| CANCELED        | Cancel update process successful     |
| CANCEL_REJECTED | Cancel update process has been rejected      |


**Example Header and Payload**

| Headers                               | MessageProperties               |                                                                           
|---------------------------------------|---------------------------------|
| type=EVENT  <br /> tenant=tenant123 <br /> topic=UPDATE\_ACTION\_STATUS   | content_type=application/json  

```json
{
"actionId":137,
"softwareModuleId":17,
"actionStatus":"DOWNLOAD",
"message":["The download has started"]
}
```

### Message to cancel an update task

| Header                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| type          | Type of the message              | Fixed string "Event"                | true
| thingId       | The ID of the registered thing   | String                              | true
| topic         | Topic to handle events different | Fixed string "CANCEL_DOWNLOAD"      | true
| tenant        | The tenant this thing belongs to | String                              | false

| Message Properties                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| content_type                 | The content type of the payload  | String                              | true

**Example Header**

| Headers                               | MessageProperties               |                                                              
|---------------------------------------|---------------------------------|
| type=EVENT <br /> tenant=tenant123 <br /> thingId=abc  <br /> topic=CANCEL\_DOWNLOAD   | content_type=application/json  


After this message has been send an action status event with either actionStatus=CANCELED or actionStatus=CANCEL_REJECTED has to be returned.

**Example Header and Payload when cancellation is successful**

| Headers                               | MessageProperties               |                                                                           
|---------------------------------------|---------------------------------|
| type=EVENT  <br /> tenant=tenant123 <br /> topic=UPDATE\_ACTION\_STATUS   | content_type=application/json  

```json
{
"actionId":137,
"softwareModuleId":17,
"actionStatus":"CANCELED",
"message":["The update was cancel."]
}
```

**Example Header and Payload when cancellation was rejected**

| Headers                               | MessageProperties               |                                                                           
|---------------------------------------|---------------------------------|
| type=EVENT  <br /> tenant=tenant123 <br /> topic=UPDATE\_ACTION\_STATUS   | content_type=application/json  

```json
{
"actionId":137,
"softwareModuleId":17,
"actionStatus":"CANCEL_REJECTED",
"message":["The cancel was not possible since the target sent an unexpected response."]
}
```
## Messages send by _hawkBit_
All messages from _hawkBit_ will send to the **sp_direct_queue** or the sended reply to property.

### Message sent by _hawkBit_ to initialize an update task


| Header                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| type          | Type of the message              | Fixed string "EVENT"                | true
| thingId       | The ID of the registered thing   | String                              | true
| topic         | Topic to handle events different | Fixed string "DOWNLOAD_AND_INSTALL" | true
| tenant        | The tenant this thing belongs to | String                              | false


| Message Properties                      | Description                      | Type                                | Mandatory                                                    
|-----------------------------|----------------------------------|-------------------------------------|----------------
| content_type                 | The content type of the payload  | String                              | true

The Java representation is DownloadAndUpdateRequest:


Payload Template

```json
{
"actionId": long,
"softwareModules":[
    {
    "moduleId": long,
    "moduleType":"String",
    "moduleVersion":"String",
    "artifacts":[
        {
        "urls":{
            "coap":"String",
            "http":"String",
            "https":"String"
            }
        }]
    }]
}
```

**Example Header and Payload**

| Headers                               | MessageProperties               |                                                                           
|---------------------------------------|---------------------------------|
| type=EVENT  <br /> tenant=tenant123 <br /> thingId=abc  <br /> topic=DOWNLOAD\_AND\_INSTALL   | content_type=application/json  

```json
{
"actionId":137,
"softwareModules":[
    {
    "moduleId":7,
    "moduleType":"firmware",
    "moduleVersion":"7.7.7",
    "artifacts":[
        {
        "urls":{
            "coap":"coap://download-from-url.com",
            "http":"coap://download-from-url.com"}
        }]
    }]
}
```
