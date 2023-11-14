Error 1:
- docker compose -f 'docker-compose.yml' up  -d 
- gets
- services.participant0.restart must be a string
- solution: in docker-compose.yml， replace ‘restart: no’ with ‘restart: "no"’