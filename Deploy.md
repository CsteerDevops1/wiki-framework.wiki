Project will be deployed on a dedicated server, thus making nginx container redundant. 
As a band-aid solution to npm problem web pages must be pre-built.

To deploy on your machine you must:
1. Build web pages with `sudo npm run build` in /web directory
2. Build from docker compose using `sudo docker-compose up --build` from project root directory

Web is accessible through `localhost:8080/` <br /> 
API documentation through `localhost:5000/api/wiki/doc`