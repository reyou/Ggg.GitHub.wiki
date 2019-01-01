* Title:	Visual Studio Code always asking for git credentials - Stack Overflow
  * Url:	https://stackoverflow.com/questions/34400272/visual-studio-code-always-asking-for-git-credentials
* Title:	Connecting to GitHub with SSH - User Documentation
  * Url:	https://help.github.com/articles/connecting-to-github-with-ssh/
  
```
$ ls ~/.ssh/
$ sudo mkdir ~/.ssh/
```

```
$ sudo ssh-keygen -t rsa -C "shipahi@trololololo.com"

Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): 
Created directory '/root/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:1234567890 shipahi@trololololo.com
```

Url: https://github.com/settings/keys
```
$ sudo cat /root/.ssh/id_rsa.pub
```


