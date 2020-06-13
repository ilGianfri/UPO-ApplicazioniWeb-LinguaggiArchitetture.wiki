# UPO-ApplicazioniWeb-LinguaggiArchitetture wiki

## Installation instructions

1. Create a migration (_Add-Migration CreateDB_) and apply it to the database (_Update-Database_) -  It may be required to temporarily unload the Slave project.
2. When first starting the Master:
   * An admin account will be created - login credentials are: 
      * email/username: admin@jobscheduler.com
      * password: P@ssW0rd123
   * A node representing the master will be created. You will need to manually add the port by editing the node.