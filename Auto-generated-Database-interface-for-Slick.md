### Auto-generated code recompilation

You should have the right code for database access already in your code, but if you want to regenerate it if the project database structure changes, you can rerun it with:

    sbt

Then within the sbt console:
    
    project codegen
    clean
    gentables

*Note*: you should never need to do this.

This uses Slick's code auto-generation feature, where the necessary code to interface with the database gets generated from the provided SQL database structure.
