Error 1:
- docker compose -f 'docker-compose.yml' up  -d 
- gets
- services.participant0.restart must be a string
- solution: in docker-compose.yml， replace ‘restart: no’ with ‘restart: "no"’

Error 2:
- sudo docker compose -f 'docker-compose.yml' up  -d
- gets
- error getting credentials - err: exit status 1, out: ``
- solution: sudo dscl . append /Groups/staff GroupMembership $(username)

Then it is runnable.