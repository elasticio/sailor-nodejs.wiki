### Sailor .env variables: 
Example: https://github.com/elasticio/sailor-nodejs/blob/master/.env

**process.env.TASK** - JSON-encoded task to execute. Should have properties: recipe, data    
**process.env.STEP_ID** - step ID to execute ("step_1", "step_2" etc.)  
**process.env.AMQP_URI**- RabbitMQ URI  
**process.env.LISTEN_MESSAGES_ON** - Name of the queue to get incoming messages from.  
**process.env.PUBLISH_MESSAGES_TO** - Rabbit exchange to publish messages to.  
**process.env.ERROR_ROUTING_KEY** - Routing key for errors.  
**process.env.REBOUND_ROUTING_KEY** - Routing key for rebounds.  
**process.env.DATA_ROUTING_KEY** - Routing key for outgoing messages.  
**process.env.MESSAGE_CRYPTO_PASSWORD** - password with which RabbitMQ message bodies are encrypted. Is used to decrypt incoming message body and to encrypt outgoing messages and errors and rebound bodies.

### Sailor logics: 

1) Check that all required .env vars are present. If some var is missing - raise error and exit with exit code 2.  
2) Connect to process.env.AMQP_URI and listen incoming messages  
3) For each incoming message - check that all required headers are present (taskId, execId, userId), decrypt message body (it's encrypted with process.env.MESSAGE_CRYPTO_PASSWORD) and JSON.parse() body to retrieve body as JSON object. It will be "msg" for component execution.
4) Do JSON.parse(process.env.TASK) to get task as JSON object. 
5) In task.recipe.nodes find node where {"id": process.env.STEP_ID}. From that node we need: compId, function.
6) Get task.data[process.env.STEP_ID]. It will be "cfg" for component execution.
7) Execute component function (function name you found on step 5) with given "msg" (received on step 3) and "cfg" (received on step 5) and listen for events: "error", "data", "rebound", "end"  
8) When error happened: ...   
9) When rebound received: ...   
10) When data received: ...   
11) When end received: ...   
12) On timeout: ...   
  
### Format of messages:   

1) **Incoming message** (from process.env.LISTEN_MESSAGES_ON queue)   

required headers: taskId, execId, userId  
body: can be empty string ('') or json-encoded object  

body is encrypted using process.env.MESSAGE_CRYPTO_PASSWORD  
(https://github.com/elasticio/sailor-nodejs/blob/master/lib/cipher.js)  

If required header is missing - raise error.

2) **Outgoing message**

required headers: taskId, execId, userId + stepId, compId, function, start, end
body: json-encoded object  
body should be encrypted using process.env.MESSAGE_CRYPTO_PASSWORD   

Outgoing message is sent to exchange process.env.PUBLISH_MESSAGES_TO with routing key process.env.DATA_ROUTING_KEY  

3) **Rebound**

required headers: taskId, execId, userId, reboundReason, reboundIteration, expiration + stepId, compId, function, start, end 
body: body of message which was incoming (it's encrypted)

Rebounded message is sent to exchange process.env.PUBLISH_MESSAGES_TO with routing key process.env.REBOUND_ROUTING_KEY  

4) **Error**

required headers: taskId, execId, userId  + stepId, compId, function, start, end 
body: json-encoded object in this format:   
{error: encode({name: '', message: '', stack: ''}), errorInput: encode({...})}  

Error is sent to exchange process.env.PUBLISH_MESSAGES_TO  
with routing key process.env.ERROR_ROUTING_KEY    



 