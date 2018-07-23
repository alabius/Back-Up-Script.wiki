## Welcome to the Back-Up-Script wiki!
The Back up script comes with a cleanup script which is used to do a clean up on the server on the event that that the size becomes large. The essence is to create a cron for auto-backup on the server which automatically run based on user settings. the cleanup script takes care of the server size cleanup. if the number of backups are more than three (3), its deletes the oldest 

## Usage
Place both scripts on the same directory. On the event that both scripts are not on the same directory, you will need to open backup.sh and edit line 47 to point to the location on backup_cleanup.sh.

## Parameters
in other to run the script you will need to pass in two parameters, the first is the backup location, and the second is the number of maximum number of backups we can have at a time. This totally depends on your specification. `[~/path/to/backup.sh] [~/path/to/backup/location] [number of total backups.]`

The number of total backups can only take digits. for instance 3

