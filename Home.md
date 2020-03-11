CsteerDevops course study project. Wiki-framework is a fillable database in wiki format, deployed using Docker containers. Can be interacted with using either Web UI or Telegram Bots. Currently is being deployed to nginx server.

Technologies: MongoDB for database, Flask for database API, React for Web UI and Telegram API.

Project scheme can be found [here](https://miro.com/app/board/o9J_kwo6HM0=/).

# WEB UI



# API



# Bots list



# Deployment procedure
Project will be deployed on a dedicated server, thus making nginx container redundant. 
As a band-aid solution to npm problem web pages must be pre-built.

To deploy on your machine you must:
1. Build web pages with `sudo npm run build` in /web directory
2. Build from docker compose using `sudo docker-compose up --build` from project root directory

Web is accessible through `localhost:8080/` <br /> 
API documentation through `localhost:5000/api/wiki/doc`
