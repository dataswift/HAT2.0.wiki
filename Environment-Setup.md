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
