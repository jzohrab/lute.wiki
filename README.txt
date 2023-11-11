This repo is obsolete.

All pages have been edited to include a warning:


for f in `find . -type f -name "*.md" | grep -v './_'`; do
  newfile="${f}.new"

  cat > $newfile <<EOF
---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


EOF

  cat $f >> $newfile

  mv $newfile $f
  echo "Done $f"
done
