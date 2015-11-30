# get some info from git

## find all authors of a file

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

## find all previous locations of a file

```
git log --format='' --name-only --follow -- FILENAME | sort | uniq
```

# rewriting a git repo

## such that only the history of some files/folders remains

* find out all filenames of the files which are currently residing in `dune/stuff/common` and store them in a file (we have to add cmake and tests here):
```
> filenames
for ii in $(find dune/stuff/common/ -type f); do git log --format='' --name-only --follow -- $ii | sort | uniq >> filenames; done
```
* sort those:
```
cat filenames | sort | uniq > filenames
```
* create a script which removes everything except those files (and any `.git*` and `.mailmap*`):
```
#!/bin/bash

for ii in $(find .)
do
    if [[ "X${ii:2}" != "X" && ${ii:2} != *".git"* && ${ii:2} != *".mailmap"* && ! -d $ii ]]
    then
        grep ${ii:2} ../filenames &> /dev/null || rm -f ${ii:2}
    fi
done
```
* filter the branch
```
git filter-branch --prune-empty --tree-filter /tmp/falbr_01_tmp/cleanup.sh master
```