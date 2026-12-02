# rathena-semiauto-backup
My repo for semi automatic rAthena server backup with Shell Scripts

# Installation
Clone this repo to your server: 
```git clone https://github.com/emersonboeira/rathena-semiauto-backup.git```

Change the backup script permission to allow it to run:
```chmod +x backup_server.sh```

Copy the config_template.conf as config.conf
```cp config_template.conf config.conf```

Update the information on the ```config.conf``` file according to your server information.

# Config File Information:
**BACKUP_DIR** -> Folder or directory where the data will be saved.

**CONF_IMPORT_SRC** -> Path to the rAthena conf/import folder, to save the server configuration.

**DB_USER** -> MariaDB user for the rAthena server.

**DB_PASS** -> MariaDB password for the rAthena server.

**DB_NAME** -> MariaDB date for the rAthena server.

# Running the backup:
Go to the backup project folder and run the script:
```./backup_server.sh```
