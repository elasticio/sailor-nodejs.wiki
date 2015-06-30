### Sailor .env variables: 
Example: https://github.com/elasticio/sailor-nodejs/blob/master/.env

**process.env.TASK** - JSON-encoded task to execute. Should have properties: recipe, data    
**process.env.STEP_ID** - step ID to execute ("step_1", "step_2" etc.)  
**process.env.AMQP_URI**- RabbitMQ URI  
**process.env.LISTEN_MESSAGES_ON** =5559edd38968ec0736000003:test_exec:step_1:messages - Name of the queue to get incoming messages from.  
**process.env.PUBLISH_MESSAGES_TO** =5527f0ea43238e5d5f000002_exchange - Rabbit exchange to publish messages to.  
**process.env.ERROR_ROUTING_KEY** =5559edd38968ec0736000003.test_exec.step_1.error - Routing key for errors.  
**process.env.REBOUND_ROUTING_KEY** =5559edd38968ec0736000003.test_exec.step_1.rebound - Routing key for rebounds.  
**process.env.DATA_ROUTING_KEY** =5559edd38968ec0736000003.test_exec.step_1.message - Routing key for outgoing messages.  
**process.env.MESSAGE_CRYPTO_PASSWORD** = password with which RabbitMQ message bodies are encrypted. Is used to decrypt incoming message body and to encrypt outgoing messages and errors and rebound bodies.

### Sailor logics: 

0) Check that all required .env vars are present. If some var is missing - raise error and exit with exit code 2.
1) Connect to process.env.AMQP_URI and listen incoming messages  
2) For each incoming message - check that all required headers are present (taskId, execId, userId) and decrypt message body (it's encrypted with process.env.MESSAGE_CRYPTO_PASSWORD).   
3) Find in process.env.TASK by process.env.STEP_ID: componentId, function name to execute, and data for this step  
4) Execute component function and listen for events: error, data, rebound, end  
5) When error happened: ...   
6) When rebound received: ...   
7) When data received: ...   
8) When end received: ...   
9) On timeout: ...   
  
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



 