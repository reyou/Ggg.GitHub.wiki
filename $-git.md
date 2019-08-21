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

### $ git help -a

```
git help -a
usage: git [--version] [--help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

available git commands in 'C:/Program Files/Git/mingw64/libexec/git-core'

  add                     gc                      reflog
  add--interactive        get-tar-commit-id       remote
  am                      grep                    remote-ext
  annotate                gui                     remote-fd
  apply                   gui--askpass            remote-ftp
  archimport              gui--askyesno           remote-ftps
  archive                 gui.tcl                 remote-http
  askpass                 hash-object             remote-https
  bisect                  help                    repack
  bisect--helper          http-backend            replace
  blame                   http-fetch              request-pull
  branch                  http-push               rerere
  bundle                  imap-send               reset
  cat-file                index-pack              rev-list
  check-attr              init                    rev-parse
  check-ignore            init-db                 revert
  check-mailmap           instaweb                rm
  check-ref-format        interpret-trailers      send-email
  checkout                log                     send-pack
  checkout-index          ls-files                serve
  cherry                  ls-remote               sh-i18n--envsubst
  cherry-pick             ls-tree                 shortlog
  citool                  mailinfo                show
  clean                   mailsplit               show-branch
  clone                   merge                   show-index
  column                  merge-base              show-ref
  commit                  merge-file              stage
  commit-graph            merge-index             stash
  commit-tree             merge-octopus           status
  config                  merge-one-file          stripspace
  count-objects           merge-ours              submodule
  credential              merge-recursive         submodule--helper
  credential-manager      merge-resolve           subtree
  credential-store        merge-subtree           svn
  credential-wincred      merge-tree              symbolic-ref
  cvsexportcommit         mergetool               tag
  cvsimport               mktag                   unpack-file
  daemon                  mktree                  unpack-objects
  describe                mv                      update
  diff                    name-rev                update-git-for-windows
  diff-files              notes                   update-index
  diff-index              p4                      update-ref
  diff-tree               pack-objects            update-server-info
  difftool                pack-redundant          upload-archive
  difftool--helper        pack-refs               upload-pack
  fast-export             patch-id                var
  fast-import             prune                   verify-commit
  fetch                   prune-packed            verify-pack
  fetch-pack              pull                    verify-tag
  filter-branch           push                    web--browse
  fmt-merge-msg           quiltimport             whatchanged
  for-each-ref            read-tree               worktree
  format-patch            rebase                  write-tree
  fsck                    rebase--helper
  fsck-objects            receive-pack

git commands available from elsewhere on your $PATH

  flow  lfs

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```