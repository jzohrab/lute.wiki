If you were using a paid service like LingQ, they'd have a backup plan in place so you wouldn't lose any data in case of technical problems.  You should do the same!

There are a few options:

* Use Lute's built-in backup feature.
* Run your own backup scripts, or use mysqldump or phpadmin or whatever
* Create your own cron job, etc.

As a techie, I feel that creating your own cron (scheduled) job is best, but if that's too tough then you can use Lute to do it for you.

# Lute's backup

Lute provides a simple backup facility that creates a database dump file (using `mysqldump`) and copies all of your term images to a backup folder that you specify.  _(First iteration of this feature delivered late March 2023, things may change in future releases if needed.)_

The keys are specified in your `.env.local` file.  Here are the keys and some notes:

```
# Enable automatic (and manual) backup via Lute? (yes/no)
BACKUP_ENABLED=true

# mysqldump command:
BACKUP_MYSQLDUMP_COMMAND=mysqldump

# Where to put backups (folder must exist):
BACKUP_DIR=/Users/yourname/Dropbox/LuteBackup

# Run backups automatically (daily)?  (yes/no)
BACKUP_AUTO=yes

# Warn if backup hasn't been run in a week? (yes/no)
BACKUP_WARN=yes
```

## BACKUP_ENABLED

This key is *required*.  Set `BACKUP_ENABLED=no` if you're handling your own backups with scripts or whatever, and `BACKUP_ENABLED=yes` if you want to run them through the Lute UI or have Lute do daily backups.

## BACKUP_MYSQLDUMP_COMMAND

This is *probably* going to just be `BACKUP_MYSQLDUMP_COMMAND=mysqldump`, but you may have a different setup for your machine.  Try setting it to `mysqldump` first and see if the backup works.

## BACKUP_DIR

This is the *existing* directory where a gzipped database export, and copy of all of your images, will be sent.  Set this to something that is backed up, such as to a DropBox folder or similar.  For me on my mac, I have this set to `BACKUP_MYSQLDUMP_COMMAND=/Users/jeff/Dropbox/LuteBackup`.

## BACKUP_AUTO

If this is set to `yes`, Lute will run the backup *from the Home page* every day.  Note that this is only from the Home page, so if you have a book open for reading for 2 weeks, it won't be backed up. :-)

## BACKUP_WARN

If this is set to `yes`, Lute will print a warning *on the Home page* if the last backup was run more than one week ago.  Again, this is only from the home page.