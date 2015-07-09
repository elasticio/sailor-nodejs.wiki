rabbitmqMsgCipher.encrypt(rawData)  
rabbitmqMsgCipher.decrypt(encData)  
  
change to   
rabbitmqMsgCipher.version(null).encrypt(rawData)   
rabbitmqMsgCipher.version('b').decrypt(rawData)   
  
- use old algorithm and MESSAGE_CRYPTO_PASSWORD when version is NULL   
- use new algorithm when version is 'b' and   
MESSAGE_CRYPTO_PASSWORD_V2  
MESSAGE_INITIAL_VECTOR_V2  
  
Version can be detected by RabbitMQ message header (headers.version).

Normal message flow: 
- Webhook or gateway-(encrypt_v1)->Runtime-(encrypt_v1)->Runtime-(encrypt_v1)->Runtime->Errors_in_MongoDB (unencrypted)

PlatformV2 message flow: 
- Scheduler--(unencrypted)-->Sailor--(encrypt_v2)-->Sailor--(encrypt_v2)-->Sailor-->Errors_in_MongoDB(encrypt_v2)-->decrypt error to show on frontend(decrypt_v2)

 