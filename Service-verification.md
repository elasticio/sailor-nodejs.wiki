1) Service is a script which is executed with these .env vars:   

POST_RESULT_URL - where to POST result of execution, JSON object  
CFG - JSON with user keys  
ACTION_OR_TRIGGER - which action or trigger to execute  
GET_MODEL_METHOD - getMetaModel or other  
  
All these .env vars are required.   
  
2) When Service.js starts, it does following: 

1) Checks process.argv[2] to understand what he should do - getMetaModel, verifyCredentials, or selectModel   
2) Find class (ACTION_OR_TRIGGER) and execute required function with parsed process.env.CFG   
3) Post response (JSON) to POST_RESULT_URL   
