Your environment is configured in the `.env` file in the project root directory, using your favorite text editor (vim, Notepad, emacs, etc).

The .env file is slightly different for Docker and non-Docker setups.  Regardless, _most_ settings in the existing .env file should be fine as defaults.  If the `.env` file says "Don't change this", then ... please don't.

# Configuration

## Docker

1. Create a directory for backups on your system somewhere (e.g., in ~/Dropbox/LuteBackup)
2. change BACKUP_HOST_DIR to that path.

Continue with "Common configuration" below.

## Non-Docker

1. Create a directory for backups on your system somewhere (e.g., ~/Dropbox/LuteBackup)
2. change `BACKUP_DIR` to that path.

Continue with "Common configuration" below.

## Common configuration

You may want to change other `BACKUP_` entries in the `.env` file.

# Notes about the Config keys

## Database

## Backup

If you were using a paid service like LingQ, they'd have a backup plan in place so you wouldn't lose any data in case of technical problems.  You should do the same!

There are a few options:

* Use Lute's built-in backup feature.
* Run your own backup scripts, cron job, etc.

As a techie, I feel that creating your own cron (scheduled) job is best, but if that's too tough then you can use Lute to do it for you.

Lute provides a simple backup facility that creates copies your Sqlite database and all of your term images to a backup folder that you specify.

Sample config section:

```
# Enable automatic (and manual) backup via Lute? (yes/no)
BACKUP_ENABLED=true

# Where to put backups (folder must exist):
BACKUP_DIR=/full/path/to/your/backup/folder

# Run backups automatically (daily)?  (yes/no)
BACKUP_AUTO=yes

# Warn if backup hasn't been run in a week? (yes/no)
BACKUP_WARN=yes
```

**Note: be sure to remove the '#' at the start of each `BACKUP_` line to enable the key!** :-)

### BACKUP_ENABLED

This key is *required*.  Set `BACKUP_ENABLED=no` if you're handling your own backups with scripts or whatever, and `BACKUP_ENABLED=yes` if you want to run them through the Lute UI or have Lute do daily backups.

### BACKUP_DIR

This is the *existing* directory where a gzipped database export, and copy of all of your images, will be sent.  Set this to something that is backed up, such as to a DropBox folder or similar.  For me on my mac, I have this set to `BACKUP_DIR=/Users/jeff/Dropbox/LuteBackup`.

### BACKUP_AUTO

If this is set to `yes`, Lute will run the backup *from the Home page* every day.  Note that this is only from the Home page, so if you have a book open for reading for 2 weeks, it won't be backed up. :-)

### BACKUP_WARN

If this is set to `yes`, Lute will print a warning *on the Home page* if the last backup was run more than one week ago.  Again, this is only from the home page.

# Config file format

Lines starting with `#` are ignored.
Settings are set per line, as `SETTING=value`, and spaces are not allowed.

For example:

```
# This line is a comment, and is ignored.

# These have spaces, and so won't work
BADEXAMPLE = something
BADEXAMPLE2=spaces between words

# These are OK:
GOOD_EXAMPLE=something_good
GOOD_EX_2="this has quotes and so is ok"
```
