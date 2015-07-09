rabbitmqMsgCipher.encrypt(rawData)  
rabbitmqMsgCipher.decrypt(encData)  
  
change to   
rabbitmqMsgCipher.version(null).encrypt(rawData)   
rabbitmqMsgCipher.version('b').decrypt(rawData)   
  
- use old algorithm and MESSAGE_CRYPTO_PASSWORD when version is NULL   
- use new algorithm when version is 'b' and   
MESSAGE_CRYPTO_PASSWORD_V2  
MESSAGE_INITIAL_VECTOR_V2  
  
Version can be detected by RabbitMQ message header,   
or by prefix in encrypted string.  