# find all authors of a file

We used to do
```
git shortlog -nse FILENAME | cut -f2
```
but that does not follow renames and old authors get lost. The following should accomplish that (and respect the mailmap):
```
git log --follow --pretty=format:"%aN" FILENAME | sort | uniq
```
The following will also print out the year:
```
git log --follow --pretty=format:"%aN %ad" --date=format:%Y FILENAME | sort | uniq
```

# find all previous locations of a file

```
git log --format='' --name-only --follow -- FILENAME | sort | uniq
```