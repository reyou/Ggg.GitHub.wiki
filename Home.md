### $ git remote set-url origin
```
git remote set-url origin https://github.com/reyou/Ggg.GitHub.git
```
### Committer's email does not follow the pattern
You need to reconfigure your email

```
$ git config user.email teoman@shipahi.net
$ git commit --amend --reset-author
$ git commit --amend 
$ git push
```

### git rm - Remove a folder from git tracking 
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

* https://www.urlencoder.org/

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

If you want to write multi line commit message then use git commit. That is when this screen shows up. To write a single line commit message use 
```
git commit -m "<commit message>". 
```
To exit out of this screen, use 
```
ctrl+x and type in y 
```
to save the commit message.

***

