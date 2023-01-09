# Upgrading Lute

## For users, the easy way

The easiest way to upgrade is:

1. Rename your current `lute_release` folder to `lute_release_old`
2. Get the [latest GitHub release](https://github.com/jzohrab/lute/releases/latest), and put it in the same folder as your `lute_release_old` folder.

It should look like this:

```
- <parent_folder>/
  lute_release_old/
     ... stuff
  lute_release.zip
```

3. Unzip `lute_release.zip` to a new `lute_release` directory

```
- <parent_folder>/
  lute_release_old/
     ...
  lute_release.zip
  lute_release/
     ...
```

4. Move your personal files from `lute_release_old` to `lute_release`, replacing the existing files:

* files: `.env.local` and `.env.test.local`
* folder: `public\userimages\`

That's it, everything should be upgraded now.  When you open Lute again, you _may_ see a message saying the database was updated, depending on what was in the updated.

## For users, a more efficient but harder way

Your computer might have tools that can unzip and update a folder in place.  If so, you can likely do some variation on the following (you'll have to find out for your own toolset):

if you have lute_release in a folder, and the zip is in the same folder, eg:

- <parent_folder>/
  lute_release.zip
  lute_release/
    ...

You can do the following:

```
cd parent_folder
unzip lute_release.zip -d lute_release -o -x .env.local -x .env.test.local
```

The same idea is likely possible on Windows, but I don't have a Win machine to test with.

## For developers

If you set up Lute via `git clone`, pull the changes as usual (pull, fetch and merge, however you usually do it).

# Clearing cache after the upgrade

Lute may misbehave after you upgrade, so after you upgrade it's a good idea to clear the cache:

Open up a Terminal window in your Lute root folder, and runn the following:

```
php composer.phar dev:nukecache
```