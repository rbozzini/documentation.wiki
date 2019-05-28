- [Conflitto](#conflitto)
- [Rebase interattivo](#rebase-interattivo)
- [Feature rientro con squash (senza conflitto)](#feature-rientro-con-squash--senza-conflitto-)
- [Release rientro con squash](#release-rientro-con-squash)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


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

## Rebase interattivo

Situazione locale con molti commit:

````
45931da commit D
541a184 commit C
2a7dd70 commit B
873adf2 commit A
````

voglio riorganizzare i commit locali:

    git rebase -i

    pick 873adf2 commit A
    s 2a7dd70 commit B
    pick 541a184 commit C
    f 45931da commit D

Viene aperto un edito per gestire i messaggi `commit A` e `commit B`:

    # This is a combination of 2 commits.
    # This is the 1st commit message:

    commit A

    # This is the commit message #2:

    commit B

Commento `commit B`:

    # This is a combination of 2 commits.
    # This is the 1st commit message:

    commit A

    # This is the commit message #2:

    # commit B

ed esco salvando.

    [detached HEAD 224a535] commit A
    Date: Sun May 26 16:57:20 2019 +0200
    1 file changed, 3 insertions(+)
    Successfully rebased and updated refs/heads/develop.

Risultato:

    d39ac46 (HEAD -> develop) commit C
    224a535 commit A

## Feature rientro con squash (senza conflitto)

Ho creato una feature e l'ho pubblicata su origin. Commit su feature prima di chiudere il branch:

    8c4c422 (HEAD -> feature/ross, origin/feature/ross)  commit 3
    1fe7768 commit 2
    6003f91 commit 1

E' stato effettuato il push dei commit.

Decido di chiudere la feature e di mergiarla in develop con un unico commit. Utilizzo l'opzione `-S`:

    git flow feature finish -S ross

GIT apre un vi in cui propone un messaggio di commit (con description) che può essere modificato:

```
Squashed commit of the following:

commit 8c4c422d1ebe97bf9b0d09f480000d33eb6b448a
Author: Rossella Bozzini <rossella.bozzini@tasgroup.it>
Date:   Mon May 27 16:52:38 2019 +0200

    commit 3

commit 1fe776834202846e4e094a7c8fc0e68be7b9f99b
Author: Rossella Bozzini <rossella.bozzini@tasgroup.it>
Date:   Mon May 27 16:51:41 2019 +0200

    commit 2

commit 6003f9153ebbaeb4fb878464ced733e830acb84f
Author: Rossella Bozzini <rossella.bozzini@tasgroup.it>
Date:   Mon May 27 16:51:03 2019 +0200

    commit 1
```


Lascio il messaggio di default, salvo e chiudo. Il workspace si sposta su develo e mostra un solo nuovo commit che corrisponde ai 3 commit sul branch:

    1d8e6e5 (HEAD -> develop)  Squashed commit of the following:

## Release rientro con squash

Ho aperto il release branch `release/0.1.2` ed effettuato tre distinti commit (di cui ho anche fatto il push). Quando ho terminato:

    git flow release finish -S 0.1.2

Come nel caso della feature chiede le'edit del messaggio di commit.

Chiede quindi il nome del tag, proponendo come default il nome del release branch `0.1.2`:

```
0.1.2
#
# Write a message for tag:
#   0.1.2
# Lines starting with '#' will be ignored.
```

Se rileva conflitti, mostra il seguente messaggio e segnala che si è in una fase di merging:

```
Auto-merging text1.txt
CONFLICT (add/add): Merge conflict in text1.txt
Automatic merge failed; fix conflicts and then commit the result.
Fatal: There were merge conflicts.

bozzinir@nbk04020 MINGW64 /d/git/corso-git/corso-git-2019-rossella (develop|MERGING)
```

Dopo aver risolto il conflitto, è necessario applicare add e commit (siamo sul ramo develop).

A questo punto su develop ho due commit: uno relativo lo squash e uno relativo il merge:

```
*   a44a525 (HEAD -> develop)  Merge da feature a develop
|\
| * 5d9c24b (tag: 0.1.2, master)  Squashed commit from release 0.1.2
* | 1d8e6e5 (origin/develop)  Squashed commit of the following:
|/
* d99ba19 (origin/master, origin/HEAD)  Nuovissimo commit
```

Il commit squash della release è presente anche sul branch master:

```
* 5d9c24b (HEAD -> master, tag: 0.1.2)  Squashed commit from release 0.1.2
* d99ba19 (origin/master, origin/HEAD)  Nuovissimo commit
```
