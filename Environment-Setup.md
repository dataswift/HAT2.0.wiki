### Environment setup

You will need to install PostgreSQL, SBT (Scala Build Tool), and Java 8.

#### Ubuntu

    # Install PostgreSQL
    sudo apt-get install postgresql postgresql-client postgresql-contrib
    sudo apt-get update
    
    # Install SBT (Scala Build Tool)
    echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823
    sudo apt-get update
    sudo apt-get install sbt
    
    # Install Java 8
    sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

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