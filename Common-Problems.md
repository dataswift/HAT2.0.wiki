### Common problems

Here we list common problems you may have encountered in this process.

#### 1. Database peer authentication failed at the top

You may have seen an error message similar to `psql: FATAL:  Peer authentication failed for user "hat20"`.

Your PostgreSQL installation is configured to use peer authentication, which means that the user in your operating system and postgres must be the same.

You can change it either to **md5** (password-based authentication) or **trust** (anyone who can connect to the server can access the database).

[This thread in Stack Overflow](http://stackoverflow.com/questions/18664074/getting-error-peer-authentication-failed-for-user-postgres-when-trying-to-ge) explains in more detail your options and implications.

You will need to edit the file `pg_hba.conf` (`/etc/postgresql/9.3/main/pg_hba.conf`, depending on your postgres version), and change the **method**. For example:

    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    local   all             postgres                                md5
    local   all             all                                     md5


#### 2. Another program is already listening to port 8080

You can specify another port or host directly in the run command. For example:

    sbt run -DapplicationHost=YOUR_IP -DapplicationPort=9090