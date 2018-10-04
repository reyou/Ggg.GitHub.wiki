***
### Undo all working dir changes including new files
* https://stackoverflow.com/questions/1090309/git-undo-all-working-dir-changes-including-new-files
* https://git-scm.com/book/sr/v2/Git-Tools-Stashing-and-Cleaning

Assuming you do want to remove cruft files or clean your working directory, you can do so with git clean. To remove all the untracked files in your working directory, you can run git clean -f -d, which removes any files and also any subdirectories that become empty as a result. The -f means force or "really do this".

```
clean -f -d
```
***