[[https://github.com/abhisheknn/dockerx/blob/master/Token%20Manager.png | alt Token Manager]]

1. Agent will ask for JWT to Token Manager.
2. Agent will then ask for Controls to Controls Manager Using JWT from first step.
3. Controls Manager will verify the JWT and Send the Controls Back to Agent.
4. Agent Will send the data to Kafka first level Producer for assigned Control.
 


