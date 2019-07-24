### git rm - Remove a folder from git tracking - Stack Overflow
  * Url:	https://stackoverflow.com/questions/24290358/remove-a-folder-from-git-tracking

Step 1. Add the folder path to your repo's root .gitignore file.
```
path_to_your_folder/
```

Step 2. Remove the folder from your local git tracking, but keep it on your disk.
```
$ git rm -r --cached path_to_your_folder/
```

### Filename too long in Git for Windows 
Url:	https://stackoverflow.com/questions/22575662/filename-too-long-in-git-for-windows

If you run Windows 10 Home Edition you could change your Registry to enable long paths.
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem 
```
in regedit and then set `LongPathsEnabled` to `1`.

```
$ git config --system core.longpaths true
$ git pull
```


### Could not read from remote repository

```
> git push origin develop:develop
Host key verification failed.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
``` 

Please make sure you have the correct access rights
and the repository exists.
```
$ cd C:\Users\shipahi\.ssh
$ cd C:\Users\shipahi\Documents\MobaXterm\slash\bin
```
```
ssh-keyscan -t rsa gitlab.ggg.com >> C:\Users\shipahi\.ssh\known_hosts
```

### Install Git 
  * Url:	https://git-scm.com/download/linux

```
$ sudo apt-get install git
$ sudo add-apt-repository ppa:git-core/ppa # apt update; apt install git
```

### Setting Credentials

```
$ git remote show origin
$ git config --get remote.origin.url
$ git remote set-url origin https://shipahi%40example.com:UrlEncodedPassword@github.com/reyou/Ggg.Github.git
$ git config --global user.email "you@example.com"
$ git config --global user.name "Your Name"
```

***
**SSH Key:**  
%USERPROFILE%\\.ssh
***
### Push Sample

```
$ git commit .
# Type commit message `<esc> :wq <enter>`
$ git push
```

### How to save a git commit message from windows cmd?
* https://stackoverflow.com/questions/13340329/how-to-save-a-git-commit-message-from-windows-cmd

![](https://i.stack.imgur.com/Gc6FJ.png)

`<esc> :wq <enter>`
That means:

* Press `Escape`. This should make sure you are in command mode
* type in `:wq`
* Press `Return`

An alternative that stdcall in the comments mentions is:

* Press `Escape`
* Press `shift+Z shift+Z` (capital Z twice).

***

### $ git --help

```
usage: git [--version] [--help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   branch     List, create, or delete branches
   checkout   Switch branches or restore working tree files
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```