# Use Spacmate with Oracle Database

## For Windows

1. Download and install [SQL Developer](https://www.oracle.com/tools/downloads/sqldev-downloads.html) and Oracle Database([Oracle Database Express Edition](https://www.oracle.com/database/technologies/xe-downloads.html) (smaller download) or [Oracle Database](oracle.com/database/technologies/oracle-database-software-downloads.html)), registration required.
2. Connect with SQL Developer to Oracle DB
    1. Create new connection in SQL Developer
    * If you are using a pre-configured VM the credentials may differ. See hints on [Oracle on MacOs](##for_macOs).   
    * If you are using the Oracle XE (and maybe Oracle Database, but not tested) the following credentials work 
        1. Username: system
        2. Password: _predefined password on installation of the DB_
        3. Hostname: localhost
        3. Port: 1521
        4. SID: XE
3. Now we need to execute some SQL statements on the oracle db. 
    1. Create a new schema, which we can use for Specmate. On default, on Oracle XE the user has to have the prefix _C##_.
         > CREATE USER C##specmate IDENTIFIED BY specmate_oracle;
    2. Grant access to the new user
         > GRANT CREATE SESSION TO C##specmate;  
         > GRANT CREATE TABLE TO C##specmate;  
         > ALTER USER C##specmate quota unlimited on USERS;
4. Now we can create a new database connection to our newly created schema




## For MacOs

As Oracle DB is not supported by MacOS, the simplest way is to download a pre-configured Linux VM where Oracle DB is pre-installed. (https://www.oracle.com/database/technologies/databaseappdev-vm.html)

For configuration of the VM see: https://www.databasestar.com/oracle-mac/

However, step 5, 6 and 7 seem to be outdated.  

Credentials for pre-configured VM: 
* Username: system
* Password: oracle 
* Service name: orcl
