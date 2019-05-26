## Conflitto

Il conflitto si presenta quando vengono apportate modifiche ad un file sia in locale che in remoto. Il file in locale viene aggiunto allo stage (add e commi) e lo vediamo, con il suo Hash, nel blog:

```
c5da29a  rbozzini  2019-05-26 08:53:59 +0200  Modifica locale 2
```

Eseguo `git fetch` (che scarica le modifiche remote senza inserirle nel grafo locale:

```
git fetch

remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/rbozzini/git-tests
   c5da29a..636bc3e  develop    -> origin/develop
```

Il log continua a mostrare solo il commit locale. Eseguo il rebase:

```
git rebase

First, rewinding head to replay your work on top of it...
Applying: Commit locale per rebase
Using index info to reconstruct a base tree...
M	test1.txt
Falling back to patching base and 3-way merge...
Auto-merging test1.txt
CONFLICT (content): Merge conflict in test1.txt
error: Failed to merge in the changes.
Patch failed at 0001 Commit locale per rebase
hint: Use 'git am --show-current-patch' to see the failed patch

Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".
```

Una volta risolti i conflitto in un editor:

```
git add .
git rebase --continue

Applying: Commit locale per rebase
Applying: Modifica locale 2
Using index info to reconstruct a base tree...
M	test1.txt
Falling back to patching base and 3-way merge...
Auto-merging test1.txt
```

Il commit remoto `636bc3e` è stato posto dietro il commit locale `c5da29a` (Modifica locale 2), che avendo cambiato parent, ha modificato l'hash (`8b7b27c`).

```
8b7b27c  rbozzini  2019-05-26 08:53:59 +0200  Modifica locale 2
636bc3e  Rossella Bozzini  2019-05-26 08:56:17 +0200  Modifica remota 2
```