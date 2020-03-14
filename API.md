# API

Code is in coreService folder. [README](https://github.com/CsteerDevops1/wiki-framework/blob/develop/coreService/README.md) <br /> 

Structure: <br /> 

coreService <br /> 
├── app.py **_main file, all the flask server configuration and endpoints are here, can be run by itself, but you should set environment_** <br /> 
├── db_api.py _**file with DAO implementation for mongodb**_ <br /> 
├── Dockerfile _used to build and run flask server, ignores .env file_ <br /> 
├── requirements.txt _requirements for this api service_ <br /> 
├── schema.json _**validation schema, both flask and databse use it**_ <br /> 
└── tests <br /> 
       ├── config.py _api host and sample of testing document are set here_ <br /> 
       ├── content _content to check attachments for api, some examples how to send content to db_ <br /> 
       │      ├── audios <br /> 
       │      ├── images <br /> 
       │      └── videos <br /> 
       ├── test_content.py _sends and deletes everything from content folder to flask api_ <br /> 
       └── test_rest.py _checks accessibility (GET/POST/DELETE/PUT) of  flask api_<br /> 

db_api uses pymongodb lib for client to mongo.
API documentation is on /api/wiki/doc, auto-generated with SwaggerUI.
API validates all the post requests with schema.json. All the communications with api are implemented over HTTP with json body. Examples of requests can be found on SwaggerUI page. 

Author and maintainer: [Mikhail](https://github.com/takikokos) <br /> 
