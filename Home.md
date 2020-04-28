CsteerDevops course study project. Wiki-framework is a fillable database in wiki format, deployed using Docker containers. Can be interacted with using either Web UI or Telegram Bots. Currently is being deployed to nginx server.

Last validated changes in [`develop`](https://github.com/CsteerDevops1/wiki-framework/tree/develop) branch.

Technologies:
- MongoDB
- Python 3.7 with framework Flask
- React
- Nginx
- Telegram API
- Docker-compose

Project schema can be found [here](https://miro.com/app/board/o9J_kwo6HM0=/). <br /> 
Database document schema.json can be found [here](https://github.com/CsteerDevops1/wiki-framework/blob/develop/coreService/schema.json)

Web UI is accessible through [http://wf.csteer.pro/](http://wf.csteer.pro/) or [http://188.124.37.185](http://188.124.37.185) <br /> 
API documentation (swagger) through [http://188.124.37.185:5000/api/wiki/doc](http://188.124.37.185:5000/api/wiki/doc) <br /> 

# RUN
To run this project execute this commands:

    curl -O https://raw.githubusercontent.com/CsteerDevops1/wiki-framework/develop/deploy.sh

    chmod a+x deploy.sh

    ./deploy.sh project_dir

If you didn't have docker-compose early, you should `logout` and `login` in your system account to add your account in docker group.

Then you need to configure `.env` files in `project_name/telegramBots/initBot/.env` and
`project_name/telegramBots/userBot/.env`. Or just leave them empty and configure later.

After that run `deploy.sh` again. 

More information about [deployment procedure](https://github.com/CsteerDevops1/wiki-framework/wiki/Deployment-procedure)

# Working

You can check that the app is working. Try:
- http://localhost:5000/api/wiki/doc for API testing
- http://localhost:8080 for WEB UI testing
- https://t.me/cs_wiki_search_bot - Search Bot
- https://t.me/cs_wiki_media_bot - Bot for adding data
- https://t.me/cs_wiki_edit_bot - Edit Bot

# Structure
All project divided into modules. Each module represents a service and contained in own folder.

List of services:
1. [Core Service](https://github.com/CsteerDevops1/wiki-framework/wiki/API)
2. [WEB UI](https://github.com/CsteerDevops1/wiki-framework/wiki/WEB-UI)
3. [Telegram Bots](https://github.com/CsteerDevops1/wiki-framework/wiki/Common-Info-about-Telegram-Bots)<br />
  3.1 [CS Wiki Search Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Search-Bot)<br />
  3.2 [CS Wiki Media Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Media-Bot)<br />
  3.3 [CS Wiki Edit Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Edit-Bot)<br />
4. [Translator](https://github.com/CsteerDevops1/wiki-framework/wiki/Translator)

# Short description of services

### [Core Service](https://github.com/CsteerDevops1/wiki-framework/wiki/API)
Core service is API for interacting with database.

### [WEB UI](https://github.com/CsteerDevops1/wiki-framework/wiki/WEB-UI)
Powered by Nginx and React. Allow to get, add, edit and delete object in database.

### [Bots list](https://github.com/CsteerDevops1/wiki-framework/wiki/Common-Info-about-Telegram-Bots)
[CS Wiki Search Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Search-Bot) - that bot allows you to search information in database. <br />
[CS Wiki Media Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Media-Bot) - that bot allows you to add data, stored in database. <br />
[CS Wiki Edit Bot](https://github.com/CsteerDevops1/wiki-framework/wiki/CS-Wiki-Edit-Bot) - that bot allows you to edit data, stored in database. You can use inline Wiki Search Bot to choose object from db.

### [Translator](https://github.com/CsteerDevops1/wiki-framework/wiki/Translator)
Background name field translator. This use Yandex Translator for translating.