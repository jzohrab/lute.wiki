As of 2023-Jan-17 in the develop branch (and after v1.0.3), Lute stores Terms (in the `words` table) and sentences (in `sentences`) as zero-width-space-joined strings.

E.g, with `[ZWS]` denoting the zero-width space character, the Term "hello there" is stored as `hello[ZWS] [ZWS]there`, and the sentence "she said hello there." is stored as `[ZWS]she[ZWS] [ZWS]said[ZWS] [ZWS]hello[ZWS] [ZWS]there[ZWS].[ZWS]`.  Using the zero-width space to mark the word borders (token borders) vastly simplifies data processing.

If you want to query the MySQL db directly, you'll need to bear this in mind, and use the octal representation of the zero-width space, `0xE2808B`, while querying.  For example, using my database as illustration:

```
mysql> select wotext from words where wotokencount = 3 and wotext like '%cardinal%';
+----------------------+
| wotext               |
+----------------------+
| punto​ ​cardinal     |
+----------------------+
```

There are actually some zero-width spaces in that string!

```
mysql> select replace(wotext, 0xE2808B, '[ZWS]') from words where wotokencount = 3 and wotext like '%cardinal%';
+------------------------------------+
| replace(wotext, 0xE2808B, '[ZWS]') |
+------------------------------------+
| punto[ZWS] [ZWS]cardinal           |
+------------------------------------+
```

If I query without taking that into account:

```
mysql> select wotext from words where wotext = 'punto cardinal';
Empty set (0.11 sec)
```

So do either of these:

```
mysql> select wotext from words where replace(wotext, 0xE2808B, '') = 'punto cardinal';
mysql> select wotext from words where wotext = concat('punto', 0xE2808B, ' ', 0xE2808B, 'cardinal');

+----------------------+
| wotext               |
+----------------------+
| punto​ ​cardinal     |
+----------------------+
```
