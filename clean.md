***
### Undo all working dir changes including new files
* https://stackoverflow.com/questions/1090309/git-undo-all-working-dir-changes-including-new-files
* https://git-scm.com/book/sr/v2/Git-Tools-Stashing-and-Cleaning

`git clean --help`

`-f`  
`--force`  
If the Git configuration variable clean.requireForce is not set to false, git clean will refuse to delete files or directories unless given -f, -n or -i. Git will refuse to delete directories with .git sub directory or file unless a second -f is given.

`-n`  
`--dry-run`  
Don’t actually remove anything, just show what would be done.

`-d`  
Remove untracked directories in addition to untracked files. If an untracked directory is managed by a different Git repository, it is not removed by default. Use -f option twice if you really want to remove such a directory.

`-x`  
Don’t use the standard ignore rules read from .gitignore (per directory) and $GIT_DIR/info/exclude, but do still use the ignore rules given with -e options. This allows removing all untracked files, including build products. This can be used (possibly in conjunction with git reset) to create a pristine working directory to test a clean build.


By default, the git clean command will only remove untracked files that are not ignored. Any file that matches a pattern in your .gitignore or other ignore files will not be removed. If you want to remove those files too, such as to remove all .o files generated from a build so you can do a fully clean build, you can add a -x to the clean command.

```
$ git clean -d -x -n
$ git clean -d -x -f
Would remove build.TMP
Would remove test.o
Would remove tmp/
```

If you ever want to see what it would do, you can run the command with the -n option, which means “do a dry run and tell me what you would have removed”.

```
$ git clean -d -n
Would remove test.o
Would remove tmp/
```

Assuming you do want to remove cruft files or clean your working directory, you can do so with git clean. To remove all the untracked files in your working directory, you can run git clean -f -d, which removes any files and also any subdirectories that become empty as a result. The -f means force or "**really do this**".

```
$ git clean -f -d
```
***