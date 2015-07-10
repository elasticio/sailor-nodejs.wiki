1) Service is a script which is executed with these .env vars:   

POST_RESULT_URL - URL where to POST the result of execution (JSON)  
CFG - JSON with user keys  
ACTION_OR_TRIGGER - which action or trigger to execute     
GET_MODEL_METHOD - 'getMetaModel'
  
All these .env vars are required.   
  
2) When Service.js starts, it does following:   
  
1) Checks process.argv[2] to understand what he should do - 'getMetaModel', 'verifyCredentials', or 'selectModel'
 
a) If he should do 'verifyCredentials', he should find CredentialsVerifier class and call verifier.verify(cfg)  
b) If service should do 'getMetaModel', he should find ACTION_OR_TRIGGER and execute trigger.getMetaModel(cfg)   
c) If service should do 'selectModel', he should ... [TBD]  

3) Post response (JSON) to POST_RESULT_URL   


