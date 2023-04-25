As described in [Configuration](Configuration#backup), Lute can do simple backups of the database and images for you.

There are two kinds of backups, "manual" and "automatic".  Both are placed in the folder you specify in your `.env` file.

* Manual backups are created when you click "create backup" from the Home page.  All of these are kept.
* Automatic backups are created every day by Lute, if you enable them.  Lute only stores a limited number of automatic backups, as specified in your `.env` file.

Here's an example on my system:

```
$ ls -1 zz_backup/
lute_backup_2023-04-20_204452.db.gz
lute_backup_2023-04-21_204512.db.gz
lute_backup_2023-04-22_204519.db.gz
lute_backup_2023-04-23_204547.db.gz
lute_backup_2023-04-24_204604.db.gz
manual_lute_backup_2023-04-19_204132.db.gz
manual_lute_backup_2023-04-19_204204.db.gz
manual_lute_backup_2023-04-19_204652.db.gz
userimages_backup/
```

* I only have 5 "automatic" backups
* I have as many `manual_` backups as I need/want
* There is only one `userimages_backup/` folder, ever.