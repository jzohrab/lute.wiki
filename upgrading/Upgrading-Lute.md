# Upgrading Lute

## For users, the easy way

1. [Stop](Starting-and-stopping) your current Lute instance, if it's running.
2. Rename your current `lute_release` folder to `lute_release_old`
3. Get the [latest GitHub release](https://github.com/jzohrab/lute/releases/latest), and put it in the same folder as your `lute_release_old` folder.

It should look like this:

```
- <parent_folder>/
  lute_release_old/
     ... stuff
  lute_release.zip
```

4. Unzip `lute_release.zip` to a new `lute_release` directory

```
- <parent_folder>/
  lute_release_old/
     ...
  lute_release.zip
  lute_release/
     ...
```

5. Move your personal files from `lute_release_old` to `lute_release`, replacing the existing files:

* files: `.env`
* folder: `data` (containing the database and userimages)

6. [Start](Starting-and-stopping) your new installation, and **verify that everything is OK!**
7. Delete `lute_release_old`

## For developers

If you set up Lute via `git clone`, pull the changes as usual (pull, fetch and merge, however you usually do it).

# Clearing cache after the upgrade

Lute may misbehave after you upgrade, so after you upgrade it's a good idea to clear the cache:

Open up a Terminal window in your Lute root folder, and runn the following:

```
php composer.phar dev:nukecache
```