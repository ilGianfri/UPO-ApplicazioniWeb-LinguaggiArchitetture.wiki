# UPO-ApplicazioniWeb-LinguaggiArchitetture wiki

## Installation instructions

1. Create a migration (_Add-Migration CreateDB_) and apply it to the database (_Update-Database_) -  It may be required to temporarily unload the Slave project.
2. When first starting the Master:
   * An admin account will be created - login credentials are: 
      * email/username: admin@jobscheduler.com
      * password (case sensitive): P@ssW0rd123
   * Two nodes representing the master and a slave will be created. By default both will have localhost as their IP and a default port.