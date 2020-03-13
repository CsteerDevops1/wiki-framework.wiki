CsteerDevops course study project. Wiki-framework is a fillable database in wiki format, deployed using Docker containers. Can be interacted with using either Web UI or Telegram Bots. Currently is being deployed to nginx server.

Technologies: MongoDB for database, Flask for database API, React for Web UI and Telegram API.

Project scheme can be found [here](https://miro.com/app/board/o9J_kwo6HM0=/).

Web UI is accessible through [http://188.124.37.185](http://188.124.37.185) <br /> 
API documentation through [http://188.124.37.185:5000/api/wiki/doc](http://188.124.37.185:5000/api/wiki/doc) <br /> 

# WEB UI
Written in React <br />
Currently is very WIP <br />

Authors and maintainers: [Andrey](https://github.com/HacksDev) and [Kirill](https://github.com/kirillr123) <br /> <br />  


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

# Bots list
https://t.me/cs_wiki_search_bot - that bot allows you to search information in database by "name" field with `/find somename` command <br />
https://t.me/cs_wiki_media_bot - that bot allows you to edit data, stored in database [TODO]


# Deployment procedure

Don't run docker-compose by yourself, docker will set wrong rights on coreService/data/db folder, which is used by mongodb.
To deploy on your ubuntu machine you need:
1. Download or copy deploy.sh script from root folder in repository on your machine (currently this file is only on develop branch)
2. Ensure that .env files are created or environment variables set in proper containers:
  - telegramBots/userBot/.env - used to set telegram proxy, api url, bot token
  - telegramBots/initBot/.env - used to set bot token <br />
  You can remove bots from docker-compose, if you don't need them
3. Run `deploy.sh project_folder` to create or update running version of this project. Project folder will be created if it doesn't exist. Script uses develop branch for now. <br />
4. It may asks for sudo access to install necessary requirements (git/docker) <br />

This will launch 5 containers
 - flask_api hosts flask server on 5000 port for api to database
 - user_bot cs_wiki_search_bot polling
 - translator this container translates names and descriptions for each not-translated document in database
 - web_ui hosts nginx on 8080, giving away web ui pages
 - mongodb_container mongo database, files in coreService/data/db