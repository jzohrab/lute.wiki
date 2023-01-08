> Note: this page is only applicable to _super-early_ adopters who used [v1.0.2](https://github.com/jzohrab/lute/releases/tag/v1.0.2) with image search saving for the few days immediately after its release, and in fact might just be limited to me.  I'm still putting it here for my own notes. jz

## Outline of the issue

In release [v1.0.2](https://github.com/jzohrab/lute/releases/tag/v1.0.2), Lute added the option to locally save files from an image search, and display them on the term hover.  At the time, the images were not formally associated with their term entries.  This worked fine but could have created some problems in the future, so just a few days later this was changed.

Users who had used that release and had started downloading images locally will need to migrate their images manually using the script ideas outlined below.  I could have fully automated the migration, but given that this potentially only impacts 2 or 3 people, if that, it didn't seem worth it.

# Process outline

Adapt this to your own needs/specs.

## copy all subfolders from `public/media/images` to `public/userimages`

## Create a text file of SQL statements to run

In terminal:

```
# go to the folder containing your images to be linked (copied in step 1 above)
$ cd /Users/jeff/Public/lute/public/userimages/1

# Get all the images
$ ls -1 > my_updates.txt

# sample content for my_updates.txt:

alhaja.jpeg
arder.jpeg
arrastrar.jpeg
... [snip] ...
ventanal.jpeg
vianda.jpeg
volutas.jpeg
```

## Edit the text file:

Strip off .jpeg for each line:

```
alhaja
arder
arrastrar
... etc.
```

Convert each line into a sql statement (I did this with emacs regexs):

```
insert into zzfiximages(f) values
('alhaja'),
('arder'),
('arrastrar'),
...
('ventanal'),
('vianda'),
('volutas')
;
```

## SQL statements to do the database updates

You'll have to open a terminal connection to your database


```
> drop table if exists zzfiximages;

> create table zzfiximages(f varchar(500));

-- Now run the sql statement built in my_updates.txt above.  Then continue:

-- verify table
> select * from zzfiximages;

-- add the image ids for each file
alter table zzfiximages add column woid int null;

-- map the term ids
update zzfiximages
inner join words on lower(zzfiximages.f) = lower(replace(wotextlc, ' ', '_'))
set zzfiximages.woid = words.woid;

-- check mappings
select * from zzfiximages;

-- Get rid of anything already done, or null things
delete from zzfiximages where woid in (select wiwoid from wordimages);
delete from zzfiximages where woid is null;

-- Check new records to be created:
select * from zzfiximages;

-- Create new mapping records.  Note the hardcoded "1" which was the subfolder name.
insert into wordimages (WiWoID, WiSource)
select
WoID,
concat('/userimages/1/', f, '.jpeg')
from zzfiximages where woid not in (select wiwoid from wordimages);

-- Check
select * from wordimages where wiwoid in (select woid from zzfiximages);

-- Find items to spot-check: specific words to check in texts, in the reading pane
select ti2txid, ti2textlc
from textitems2
inner join words on woid = ti2woid
inner join wordimages on wiwoid = woid
where ti2txid in (select distinct ti2txid from textitems2 where ti2woid in (select woid from zzfiximages))
order by ti2txid;

```

## Refresh the production/dev cache

The framework that this project uses caches code, and some things might need a kickstart.  In the root folder of Lute, do the following:

```
composer dev:nukecache

or 

php composer.phar dev:nukecache
```

## Do the spot-check

Using the `ti2txid` values in the "spot-check" query above, check that things were moved over correctly.

## Clean up

Back in MySQL terminal:

```
# clean up
drop table zzfiximages;
```

That's the process for one language, and is the process I used to migrate about 60 images for Spanish words.  If you have multiple languages, you'll need to do the same for all of them.

> Again note: this page is only applicable to _super-super-early_ adopters who used [v1.0.2](https://github.com/jzohrab/lute/releases/tag/v1.0.2) with image search saving for the few days immediately after its release.  This probably does not include you!
