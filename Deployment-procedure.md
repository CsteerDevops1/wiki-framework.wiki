Don't run docker-compose by yourself, docker will set wrong rights on coreService/data/db folder, which is used by mongodb.
To deploy on your ubuntu machine you need:
1. Download or copy deploy.sh script from root folder in repository on your machine (currently this file is only on develop branch)
2. Ensure that .env files are created or environment variables set in proper containers:
  - telegramBots/userBot/.env - used to set telegram proxy, api url, bot token
  - telegramBots/initBot/.env - used to set bot token <br />
  You can remove bots from docker-compose, if you don't need them
3. Run `deploy.sh project_folder` to create or update running version of this project. Project folder will be created if it doesn't exist. Script uses develop branch for now. <br />
4. It may asks for sudo access to install necessary requirements (git/docker) <br />

This will launch 6 containers
 - flask_api hosts flask server on 5000 port for api to database
 - user_bot cs_wiki_search_bot polling, bot that allows you to search information in database by "name" field
 - init_bot cs_wiki_media_bot polling, bot that allows you to edit data, stored in database 
 - translator this container translates names and descriptions for each not-translated document in database
 - web_ui hosts nginx on 8080, giving away web ui pages
 - mongodb_container mongo database, files in coreService/data/db