### Packaging and running

The code can be packaged using standard sbt commands, e.g.

    sbt stage
    
or

    sbt docker:stage
    
For running in respective environments

The `deployment` directory provides simple scripts and configuration for running on Heroku and IBM BlueMix as well as plain Docker setup

### Docker

If you use docker, the official HAT can be configured with a number of environment variables and instantiated as two docker containers: one for the database and one for the core HAT:

    name=myhat

    docker run\
      -e "DATABASE=$name"\
      -e "DBUSER=$name"\
      -e "DBPASS=$name"\
      -e "POSTGRES_PASSWORD=$name"\
      -e "POSTGRES_USER=$name"\
      -e "POSTGRES_DB=$name"\
      -e "HAT_OWNER=$name@gmail.com"\
      -e "HAT_OWNER_NAME=$name"\
      -e "HAT_OWNER_PASSWORD=$name"\
      -d --name hat-postgres-$name hubofallthings/hat-postgres

    docker run\
      -e "DATABASE=$name"\
      -e "DBUSER=$name"\
      -e "DBPASS=$name"\
      -e "POSTGRES_PASSWORD=$name"\
      -e "POSTGRES_USER=$name"\
      -e "POSTGRES_DB=$name"\
      -e "HAT_OWNER=$name@gmail.com"\
      -e "HAT_OWNER_NAME=$name"\
      -e "HAT_OWNER_PASSWORD=$name"\
      -d --name hat-$name --link hat-postgres-$name -p $port:8080 hubofallthings/hat