## Welcome to the Back-Up-Script wiki!
The Back up script comes with a cleanup script which is used to do clean up on the server on the event that that the size of all zipped up files for the specific backup become too large.

The essence is to create a cron script for automatic backing up on the server, which runs based on user settings (arguments passed into the script). the cleanup script (**which is embedded in the backup script**) will delete the oldest backup file, **based on the maximum number of backup files that has been configured** (in the script) FOR THAT SPECIFIC BACKUP. if the number of backups are more than (**_X_**), its deletes the oldest file for that backup once the number of files for that backup exceeds **_X_** 


***


## Usage
Place both scripts within the same directory. In the event that both scripts are not in the same directory, you will need to open backup.sh and edit line 47 to point to the location where the backup_cleanup.sh file can be found.

***

## Parameters
in other to run the script you will need to pass in two parameters. 

**The first parameter/argument** (_$1_) is the directory/file you want to be backed up, this is usually a path, and can be an absolute path, or a relative path.

Absolute Path Example: `/Users/sunday.alabi/Documents`
Relative Path Example: `./Documents`

**The second parameter/argument** (_$2_) is the maximum number of backups a particular backup/directory can have within the backup directory (which is set in the script as `~/backup`, _~ represents your home directory_ ). 

`{PATH TO EXECUTING SCRIPT}                 {$1}                                        {$2} `
`[~/path/to/backup.sh] [~/path/to/directory/you/want/to/be/backed-up] [maximum-number-of-backups-allowed-in-dir]`

_The number of total backups can only take an integer. for instance 3_

Example: `~/bash_scripts/backup.sh ~/dev.ruffntumblekids.com 5`

The preceding command will run the backup script on the ~/dev.ruffntumblekids.com directory, compressing and zipping it up, and storing it in the ~/backup directory, however if there are 5 backed up zip files for the ~/dev.ruffntumblekids.com directory that are already in existence, then the script will delete the oldest zip file for the specific backed up directory/file and ONLY then create a new one.



