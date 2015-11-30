# find all authors of a file

We used to do
```
git shortlog -nse ' + filename + ' | cut -f2
```
but that does not follow renames and old authors get lost. The following should accomplish that (and respect the mailmap):
```
git log --follow --pretty=format:"%aN" filename
```
