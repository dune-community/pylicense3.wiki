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

## find all files which are currently not modified

* store all modified files
```
git ls-files -m | sort > modified-files
```
* check each file in the tree if it is modifie
```
for ii in $(git ls-tree -r --name-only HEAD | sort); do grep -x $ii modified-files &> /dev/null || echo $ii; done
rm modified-files
```

# rewriting a git repo

## such that only the history of some files/folders remains

* find out all filenames of the files which are currently residing in `PATH/` and store them in a file:
```
> filenames
for ii in $(find PATH/ -type f); do git log --format='' --name-only --follow -- $ii | sort | uniq >> filenames; done
```
* sort those:
```
cat filenames | sort | uniq > filenames
```
* filter the branch and remove everything except those files (and any `.git*` and `.mailmap*`):
```
git filter-branch --prune-empty --tree-filter 'for ii in $(find .); do [[ "X${ii:2}" != "X" && ${ii:2} != *".git"* && ${ii:2} != *".mailmap"* && ! -d $ii && ! $(grep -x ${ii:2} FILENAMES) ]] && rm -f $ii || echo -n; done' BRANCH
```
* remaining issues when applied to dune-stuff:
  * the old `dune` link also has to be removed
  * an empty initial commit remains

## to apply clang-format on each commit

* store the desired clang-format specifications outside of repo (i.e., one level higher)
* filter the branch and apply clang-format twice (does not seem to be a projection)
```
git filter-branch -f --prune-empty --tree-filter 'for ii in $(find . -name \*.hh -o -name \*.cc -o -name \*.cxx -o -name \*.hxx -o -name \*.h.cmake); do cp CLANG_FORMAT_FILE .; clang-format -i -style=file ${ii:2}; clang-format -i -style=file ${ii:2}; git checkout -- .clang-format &> /dev/null; done; echo -n' BRANCH
```