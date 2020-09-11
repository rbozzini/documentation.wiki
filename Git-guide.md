# Piccola guida ai comandi Git

- [GIT config](#git-config)
  * [Personalizzare i comandi](#personalizzare-i-comandi)
  * [Alias utili](#alias-utili)
- [Lavorare con il repository locale: add, commit, stash](#lavorare-con-il-repository-locale--add--commit--stash)
  * [Add](#add)
  * [Commit](#commit)
  * [Stash](#stash)
- [Cosa sono i git fast forwards](#cosa-sono-i-git-fast-forwards)
- [Lavorare con il repository remoto: git fetch, push, pull](#lavorare-con-il-repository-remoto--git-fetch--push--pull)
  * [push](#push)
  * [pull/fetch](#pull-fetch)
  * [Tag](#tag)
- [Integrazione tra branch: rebase](#integrazione-tra-branch--rebase)
- [Riscrivere la storia](#riscrivere-la-storia)
  * [Amend](#amend)
  * [Rebase](#rebase)
  * [Revert e reset](#git-revert-e-reset)
- [Cherry pick](#cherry-pick)
- [Log](#log)
  * [Opzioni applicabili](#opzioni-applicabili)
- [Remote](#remote)
- [Branch](#branch)
- [Diff](#diff)
- [GitFlow](#gitflow)
  * [Inizializzazione](#inizializzazione)
  * [Workflow](#workflow)
  * [Riferimenti](#riferimenti)
- [Link utili](#link-utili)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## GIT config

GIT ha 4 diversi livelli di configurazione:

| Livello | Nome | Path | Descr |
| --- | --- | --- | --- |
| 1 | System | `.gitconfig` | Configurazione di sistema (applicata a tutti gli utenti e tutti i repository) |
| 2 | **User global** | `~/.gitconfig` | A livello utente su tutti i repository |
| 3 | User global 2 |  |  |
| 4 | **Repository** | `[repo-path].git/config` | Locali al repository |

Le configurazioni sono valutate in questo ordine ed è valida l'ultima letta. Quindi se ad esempio abbiamo la seguente situazione per la configurazione `user.name`:

| Config | Value |
| --- | --- |
| global | userA |
| repo1 | userB |
| repo2 | [no config] |

I commit di repo1 riporteranno userB, quelli di repo2 userA.

Il comando `git config` permette di accedere alla configurazione git:

- `git config`: configurazione repository
- `git config --global`: configurazione utente globale

| cmd | descr |
| --- | --- |
| `git config --list --show-origin` | Mostra tutte le configurazioni globali (se viene lanciato dalla cartella di un repository, mostra anche he la configurazione del repository. |
| `git config list` | Mostra la configurazione del repository. |
| `git config --global list` | Mostra la configurazione globale utente. |
| `git config user.name "Rossella Bozzini"` | Modifica lo username a livello di progetto (se si desidera utilizzare diversi username per i diversi progetti). |
| `git config --global user.name "Rossella Bozzini"` | Modifica lo username a livello globale. |
| `git config user.email "my-email@me.eu"` | Modifica l'email a livello di progetto (se si desidera utilizzare diverse email per i diversi progetti). |
| `git config --global user.email "my-email@me.eu"` | Modifica l'email a livello globale. |

### Personalizzare i comandi

E' possibile definire un **alias** per un comando complesso con un nome per semplificarne l'utilizzo:

    git config --global alias.<alias_comando> "<comando git>"

Esempio (shortcut per avere l'elenco dei file in stage):

    git config --global alias.staged "git ls-files --abbrev --stage"

A questo punto il comando con alias:

    git staged

equivale a:

    git ls-files --abbrev --stage

Oppure si può aggiungere direttamente l'alias nel file `/home/[user]/.gitconfig` (`C:/Users/[user]/.gitconfig` su Windows):

    [alias]
        staged = ls-files --abbrev --stage

### Alias utili

| alias | comando | descrizione |
| --- | --- | --- |
| `git staged` | `git ls-files --abbrev --stage` | Elenco file nello stage |
| `git l` | `log -20 --oneline --no-merges --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'` | History. Opzioni:<br>`git l -10`  Mostra i 20 commit più recenti (ad esclusione dei merge commit).<br>`git l --graph`  Mostra il grafo.<br>`git l --name-status`  Visualizza per ogni commit i file coinvolti con il loro stato. |
| `git lt` | `log --oneline --no-merges --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'` | Come git l ma mostra tutti i commit. |
| `git lg` | `log --oneline --graph --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s' | Mostra il grafo di tutti i commit (inclusi i merge commit). |
| `git lm` | `log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s' | Mostra tutti i commit (inclusi i merge commit). |
| `git in` | !git fetch && git log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset) %s' ..@{u} | Commit presenti su remote e non in locale. Esegue un fetch |
| `git out` | git log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset) %s' @{u}.. | Commit in uscita |
| `git files [hash]` | `git diff-tree --oneline --name-status -r` | Elenco file inclusi in un commit con indicazione dello stato. Es: `git files 126ecfb2` |
| `git puff` | `git ls-files --abbrev --stage` | Esegue il pull solo se non presenta conflitti. |
| `git staged` | `git pull --ff-only` | Mostra i file nell'indice in attesa di commit. |
| `git c` | `git config --list --show-origin` | Mostra tutte le configurazione di git. |

Alias da aggiungere a `<home>/.gitconfig`

```
[alias]
	l = log -20 --oneline --no-merges --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'
	lt = log --oneline --no-merges --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'
	lg = log --oneline --graph --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'
	lm = log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'
	in = !git fetch && git log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset) %s' ..@{u}
	out = log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset) %s' @{u}..
	d = difftool
	files = diff-tree --oneline --name-status -r
	puff = pull --ff-only
	staged = ls-files --abbrev --stage
	c = config --list --show-origin
```

## Lavorare con il repository locale: add, commit, stash

### Add

Aggiunge uno o più file all'indice (stage).

| cmd | descr |
| --- | --- |
| `git add -A` | Inserisce in stage tutti i file, *untracked* (non ancora presenti nell'indice), *eliminati* e *modificati* |
| `git add .` | Inserisce in stage tutti i file, *untracked* (non ancora presenti nell'indice) e *modificati*. NON inserisce gli *eliminati* |
| `git add -u` | Inserisce in stage tutti i file, *eliminati* e *modificati*. NON inserisce gli *untracked*. |

### Commit

Preleva i file nello stage e li predispone al commit. Il commit è figlio direttamente di HEAD.

| cmd | descr |
| --- | --- |
| `git commit -m "Messaggio"` | Include nel commit tutti i file presenti nello stage e assegna il messaggio. |
| `git commit -am "Messaggio"` | Include nel commit tutti i file *tracked*, ovvero i file già inseriti nell'indice (modificati o cancellati): non prende in considerazione i file non presenti nell'indice (ovvero non ancora noti a git) |
| `git commit --amend` | Per aggiungere/togliere/modificare file al commit precedente. |

[Fare i giocolieri con i commit](https://get-git.readthedocs.io/it/latest/obiettivo_4.html)

### Stash

Permette di riporre temporaneamente le proprie modifiche per recuperarle successivamente. Può essere utile ad esempio quando abbiamo una attività in corso e dobbiamo momentaneamente spostarci su un'altra attività ma non siamo pronti per committare.

Lo stash **è applicato**:

- alle modifiche a file presenti nella staged area
- alle modifiche a file nella working dir ma già presenti nella staged area

Lo stash **NON è applicato**:

- a nuovi file nella working dir non ancora presenti nella staged area
- a file nella ignored list

| cmd | descr |
| --- | --- |
| `git stash` | Sposta tutto ciò che è **uncommitted** (sia file **staged** che **unstaged**) nello stash. E' quindi possobile continuare a lavorare eseguendo modifiche, commit, push. Lo shash è nel repository locale. |
| `git stash pop` | Riporta il contenuto dello stash nella working directory (unstaged) o nella staged area. Il contenuto è contemporaneamente **rimosso dallo stash**. In caso di stash multipli, preleva  l'ultimo stash inserito. |
| `git stash apply` | Come `pop` ma non rimuove i file dallo stash. Utile quando si desidera **applicare lo stash su più branch**. |
| `git stash -u` | Inserisce nello stash anche i file *untracked* (non presenti nella stage area) |
| `git stash -a` | Inserisce nello stash anche i file *untracked* (non presenti nella stage area) e i file *ignored* |
| `git stash save "message"` | Etichetta lo stash con il messaggio |
| `git stash list` | Visualizza tutti gli stash effettuati |
| `git stash pop` | Preleva l'ultimo stash inserito |
| `git stash pop stash@{2}` | Permette di prelevare uno stash anche se non è l'ultimo | 
| `git stash show` | Mostra i file modificati presenti nello stash |
| `git stash show -p` | Mostra i dettagli dei file modificati presenti nello stash |
| `git stash branch nome_branch nome_stash` | Crea il branch `nome_branch` applicandogli lo stash `nome_stash`. Utile quando il branch corrente è in conflitto con i file nello stash. |
| `git stash drop nome_stash` | Elimina lo stash `nome_stash` |
| `git stash clear` | Elimina tutti gli stash |

Se le modifiche ai file del branch confliggono con le modifiche presenti nello stash, è possibile gestirli creando un nuovo branch a cui applicare le modifiche presenti nello stash:

## Cosa sono i git fast forwards

Git esegue un **fast forward** quando un branch rientra in un altro branch (`git merge branch`, ad esempio quando una feature branch rientra nel develop) senza che quest'ultimo abbia introdotto modifiche rispetto all'istante del distacco del branch. Git riconosce questa particolare situazione e si limita a spostare in avanti il puntatore del master al commit del branch, senza eseguire alcun merge. A questo punto è possibile eliminare il branch.

Ad esempio dobbiamo eseguire una hotfix sulla versione in produzione (master) e al momento stiamo lavorando sul ramo develop. Ci spostiamo sul master (`git checkout master`) e definiamo un branch di hotfix:

    git checkout -b 'hotfix'

Lavoriamo sul ramo hotfix, eseguiamo i test e infine committiamo le modifiche. Ci spostiamo sul master ed eseguiamo il merge:

    git checkout master
    git merge hotfix

Git risponde specificando di aver eseguito un *fast forward*. A questo punto è possibile eliminare il branch di hotfix:

    git branch -d hotfix

## Lavorare con il repository remoto: git fetch, push, pull

### push

    git push <remote> <branch>

Git impedisce il push se necessita di un non-fast-forward merge. 

| cmd | descr |
| --- | --- |
| `git push` | Porta i commit presenti nel repository locale nel repository remoto (origin). L'operazione è eseguita solo se non necessita di uno fast-forward |
| `git push --force` | Forza il push nel caso in cui sia presente un non-fast-forward. **NON utilizzare MAI questa opzione**. |
| `git push --all` | Il push riguarda tutti i branch locali, non solo il branch corrente. |
| `git push --tags` | Invia al repository remoto tutti i tag locali. |

### pull/fetch

| cmd | descr |
| --- | --- |
| `git pull` | Esegue i seguenti comandi in sequenza: `git fetch` + `git merge`. Il merge costruisce un nuovo commit locale che contiene un merge tra le modifiche locali e le modifiche riportate dal remote. |
| `git pull --rebase` | Esegue i seguenti comandi in sequenza: `git fetch` + `git rebase`. Non crea un nuovo commit, ma copia le modifiche di remote inserendole nella history locale e accodando a queste la posizione attuale. Pone le modifiche locali davanti a quelle del remote. |
| `git pull --no-commit` | Esegue il fetch ma non inserisce un nuovo commit |
| `git fetch` | Esegue la sincronizzazione con il remote senza alterare lo stato del repository locale. |

E' possibile configurare `git pull` affinchè esegua sempre `git pull --rebase`:

    git config --global branch.autosetuprebase always

### Tag

| cmd | descr |
| --- | --- |
| `git tag`<br>`git tag -l "4_3_3_*"` | Visualizza la lista di tag definiti |
| `git tag -a 4_3_3 -m "Release 4_3_3"` | Aggiunta di un tag |
| `git push origin 4_3_3` | Pubblicazione di uno specifico tag |
| `git push --tags` | Pubblicazione di tutti i tag definiti. |
| `git checkout 4_3_3` | Checkout di un tag (ovvero di uno specifico commit). |
| `git checkout -b branch_name tag` | Creare un nuovo branch a partire da un tag (Es: `git checkout -b branch_4_3_3 4_3_3` |
| `git tag -d 4_3_3`<br><br>`git push origin :refs/tags/4_3_3` | Eliminare un tag in locale e in remoto |

> Attenzione - Il checkout di una singola versione produce un *detached HEAD* state: _In **detached HEAD** state, if you make changes and then create a commit, the tag will stay the same, but your new commit won’t belong to any branch and will be unreachable, except for by the exact commit hash._

## Integrazione tra branch: rebase

Rebase e merge consentono l'integrazione di un branch con un altro. Rebase consente di mantenere una history lineare, mentre merge fonde i commit creando un nuovo commit. Lo scenario tipico vede un branch feature che diverge dal master. Si vuole riportare gli update del master sul branch mantenendo la history del branch pulita.

## Riscrivere la storia

Git fornisce comandi per riscrivere la storia. Si tratta di comandi che possono avere come effetto collaterale la perdita di informazioni. I comandi principali sono:

- `--amend`
- `git rebase`
- `git reflog`

### Amend

    git commit --amend

Consente di riscrivere l'ultimo commit. Git non modifica il commit, ma lo sostituisce con un nuovo oggetto.

    git commit --amend -m "an updated commit message"

Consente di modificare solo il messaggio dell'ultimo commit (se non ci sono file nello stage).

    git add .
    git commit --amend --no-edit

Consente di aggiungere/modificare/eliminare file dall'ultimo commit senza modificare il messaggio.     

### Rebase

Permette di modificare vecchi commit e di collassare più commit in uno. Consente quindi davvero di riscrivere la storia. Un rebase interattivo:

    git rebase -i

Permette di riordinare i commit.

Un utilizzo tipico consiste nel ripulire la history di un feature branch prima di rientrare in develop. Consente di eliminare commit obsoleti, o collassare insieme commit ininfluenti.

### Git revert e reset

    git revert HEAD

Elimina l'ultimo commit aggiungendo un commit che lo annulla. Serve per agire sull'ultimo commit quando è già stato effettuatu un push.

    git reflog

Permette di visualizzare le ultime azioni effettuate. Esempio:

```
3ab58ae (HEAD -> master, origin/master, origin/HEAD) HEAD@{0}: commit: Ticket handling errors (inizio)
e6929e6 HEAD@{1}: commit: Finita migration
e259f1c HEAD@{2}: commit: Capitolo 2
79911b7 HEAD@{3}: pull: Fast-forward
eb7a02a HEAD@{4}: pull: Fast-forward
a9874fc HEAD@{5}: pull: Fast-forward
91ea3a7 HEAD@{6}: reset: moving to HEAD
91ea3a7 HEAD@{7}: pull: Fast-forward
89bdf6b HEAD@{8}: commit: Esempi Consumer
1100e55 HEAD@{9}: commit: Consumer
83f6219 HEAD@{10}: pull: Fast-forward
50f23a2 HEAD@{11}: pull: Fast-forward
7f063f8 HEAD@{12}: pull: Fast-forward
8f560eb HEAD@{13}: pull: Fast-forward
64c3c0d HEAD@{14}: clone: from https://github.com/rbozzini/java-performance.git

```

Il seguente comando:

    git reset --hard HEAD@{Your offset of choice}

permette di tornare al momento prescelto. 

Un comando molto magico:

    git reset $(git merge-base master $(git rev-parse --abbrev-ref HEAD))

Si tratta in realtà di tre comandi in cascata:

`git rev-parse --abbrev-ref HEAD` rende il nome del branch corrente.  
`git merge-base master $(name of your branch)` cerca il miglior nodo padre tra il branch master e il branch in cui ci si trova. Si tratta spesso del momento in cui si è creato il branch. Il comando rende l'hash.  
`git reset $(hash of the branch creation)` undo di tutti i commit, i merge, i rebase, ecc, ma mantiene le proprie modifiche ai file.




## Cherry pick

`git cerry-pick` è un comando utile, ma non è da considerarsi una *best practice*. E' sempre preferibile un normale merge. In alcune rare situazioni, il comando **cherry-pic** è necessario:

- **Team collaboration**: in alcune situazioni è possibile che vi sia codice replicato in diversi contesti (ad esempio: una stessa struttura dati condivisa tra backend e forntend). E' possibile quindi riportare lo stesso commit in ambiti diversi.
- **Bug hotfixes**: se si presenta un bug in produzione, si avvia un branch feature per il risolvere il problema. Può capitare di riscontrare un altro bug. Con cherry-pick è possibile riportare immediatamente la modifica sul branch master per evitare che si propaghi da altri clienti.
- **Undoing changes and restoring lost commits**: un brach feature viene abbandonato e mai mergiato. Git non perde però memoria dei commit effettuati ed è possibile prolevarli in modo selettivo per urilizzarli in un nuovo branch.

| cmd | descr |
| --- | --- |
| `git cherry-pick A` | Esegue il cerry pick del commit identificato dal commit hash A |
| `git cherry-pick A B` | Esegue il cerry pick dei commit identificati dai commit hash A e B |
| `git cherry-pick A..B` | Esegue il cerry pick di tutti i commit compresi tra i commit A e B (A più vecchio di B) |

## Log

Mostra la history dei commit. Può essere personalizzata in base alle esigenze. 

| cmd | descr |
| --- | --- |
| `git log --oneline --format=format:'%C(yellow)%h%C(reset) %C(magenta)%<(20)%an%C(reset) %C(cyan)%ai%C(reset) %C(yellow)%d%C(reset)  %s'` | Commit history. Alias `git mylog` |
| `git log --follow -p -- [filename]` | **File history**: mostra le righe aggiunte/modificate/cancellate nei diversi commit. |
| `git shortlog [filename]` | Log conciso dei commit contenenti un file (file opzionale) |
| `git diff-tree --name-status -r [commit-hash]` | Elenco file inclusi in un commit con indicazione dello stato.<br>Alias = files<br>Esempio: `git files 126ecfb2` |

### Opzioni applicabili

| opzione | descr |
| --- | --- |
| `--oneline` | Condensa ogni commit in una riga |
| `--grep` | Filtro sul messaggio |
| `--decorate` | Inserisce per ogni commit l'indicazione del branch e dei tag |
| `--graph` | Visualizza il grafo |
| `--name-status` | Visualizza per ogni commit i file coinvolti con il loro stato |

## Remote

Lista delle connessioni remote. Il default è `origin`. Le connessioni remote sono gestite nel file `./.git/config`.

| cmd | descr |
| --- | --- |
| `git remote` | Elenco connessioni remote |
| `git remote -v` | Elenco connessioni remote (con visualizzazione dell'URL) |

## Branch

Lista dei branch.

| cmd | descr |
| --- | --- |
| `git branch` | Elenco branch locali. In verde e con asterisco il branch corrente |
| `git branch -r` | Elenco branch remoti. |
| `git branch -a` | Elenco di tutti i branch, locali e remoti. |
|`git checkout branch_name`| Scaricare localmente un branch remoto. Può essere necessario lanciare prima il comando `git fetch origin` |
| `git checkout -b newbranch tag`<br>`git push origin tag` | Creare un nuovo branch a partire da un tag e pubblicarlo |
| `git branch -D branch_name` | Eliminare un branch localmente |
| `git push --delete origin branch_name` | Eliminare un branch sul remote |
 
## Diff

| cmd | descr |
| --- | --- |
| `git fetch && git log --oneline ..@{u}` | Elenco dei commit in ingresso. |
| `git show be3e995 --name-only` | Elenco file in un commit. Per vedere le modifiche, non inserire l'opzione. |
| `git diff filename` | Modifiche di un file nella working dir rispetto all'indice |
| `git diff oldercommit targetcommit` [-- filename] | Modifiche nei file del targetcommit rispetto a oldercommit (è sinonimo di `git diff oldercommit..targetcommit`). Se si specifica un filename (con `-- filename`) vengono mostrate solo le diff relative quel file |
| `git diff --cached oldercommit -- filename` | Modifiche apportate a filename nel commit in stage rispetto a targetcommit |
| `git fetch origin develop`<br><br>`git diff origin/develop -- [local-path]` | Modifiche in filename tra local repo e remote repo |

E' possibile configurare un tool di diff esterno (nell'esempio ho configurato Visual Studio Code):

```
[diff]
    tool = vscode
[difftool "vscode"]
    cmd = code --wait --diff $LOCAL $REMOTE
```

Sostituendo nei comandi sopra `diff` con `difftool` è possibile visualizzare le modifiche nel tool esterno scelto.

La stessa configurazione può essere fatta per il merge:

```
[merge]
    tool = vscode
[mergetool "vscode"]
    cmd = code --wait $MERGED
```

## GitFlow

![gitflow](https://github.com/rbozzini/documentation/blob/master/img/git_guide/git-model%402x.png)

### Inizializzazione

L'inizializzazione va fatta per ogni repo.

    git flow init

Questo comando agisce solo localmente. Crea il branch **develop** e chiede come nominare i branch feature, release ed hotfix (si consiglia di mantenere i default suggeriti).

### Workflow

Significato ed utilizzo dei branch di gitflow:

| Branch | Permanente | Utilizzo |
| --- | --- | --- |
| **master** | si | Mantiene la storia ufficiale dei rilasci, che vengono opportunamente taggati. Contiene una *forma abbreviata della storia*. |
| **develop** | si | Ramo di integrazione delle **feature**. Mantiene *tutta la storia*. |
| **feature** | no | Rami per lo sviluppo delle **feature**. I branch **feature** sono staccati da **develop**. Non interagiscono mai direttamente con **master**. |
| **release** | no | Quando **develop** contiene tutte le feature necessarie per il rilascio, vieve distaccato dal ramo **develop** un ramo **release**. A questo punto inizia la fase di rilascio. Non possono essere aggiunte nuove feature, solo *bug fix* (risoluzione dei bug emersi in fase di test) e generazione della documentazione. Quando la fase di rilascio è conclusa, il ramo viene mergiato in **master** (taggato). Viene mergiato anche in **develop** per consentire il merge dei bug fix introdotti. Questo ramo consente allo sviluppo di proseguire con le feature per il rilascio futuro contemporaneamente agli aggiustamenti necessari per il rilascio in corso. |
| **hotfix** | no | Consente di fixare velocemente bug rilevati in produzione. A differenza dei branch release e feature, il branch **hotfix** è distaccato direttamente da **mastel**. Quando il fix è stato completato, il branch viene mergiato sia in **master** che in **develop**. |

Dettaglio dei comandi per lavorare con i branch non permanenti:

| Branch | Comando git-flow | Comandi git | Azioni | Info |
| --- | --- | --- | --- | --- |
| **feature** | `git flow feature start my_feature` | - `git checkout develop`<br>- `git checkout -b my_feature` |  | Crea un nuovo branch feature a partire da develop e sposta la working dir su di esso. E' necessario eseguire il comando dal branch **develop** |
|  | `git flow feature finish my_feature` | - `git checkout develop`<br>- `git merge my_feature` | - Merge di feature_branch in develop<br>- Rimuove il feature_branch<br>- Sposta la working dir su develop | Chiusura del feature branch. |
|  | `git flow feature publish my_feature` |  |  | Pubblica la feature sul remote (se necessario lavorare in collaborazione). |
|  | `git flow feature pull origin my_feature` |  |  | Scaricare sul repository locale una feature. |
| **release** | `git flow release start 2.5.0` | - `git checkout develop`<br>- `git checkout -b release/2.5.0` |  | Nuovo branch di release |
|  | `git flow release publish '2.5.0'` |  |  | Pubblica la release per permettere a tutti di collaborare. |
|  | `git flow release finish '2.5.0'` | - `git checkout master`<br>- `git merge release/2.5.0` | - Merge del branch release in master<br>- Tag del rilascio utilizzando il nome del branch release<br>- Merge del branch release in master develop<br>- Rimuove il branch release | Necessario anche eseguire il push dei tag: `git push origin --tags` |
| **hotfix** | `git flow hotfix start 2.5.0.1` |  - `git checkout master`<br>- `git checkout -b hotfix/2.5.0.1` |  | Nuovo branch di hotfix |
|  | `git flow hotfix finish 2.5.0.1` | - `git checkout master`<br>- `git merge hotfix_branch hotfix/2.5.0.1`<br>- `git checkout develop`<br>- `git merge hotfix_branch hotfix/2.5.0.1`<br>- `git branch -Dhotfix/2.5.0.1`  |  | Chi8usura del branch di hotfix con merge in master e develo. |

Azioni scatenate da un comando `git flow feature finish my_feature`:

- The feature branch 'feature/my_feature' was merged into 'develop'
- Feature branch 'feature/my_feature' has been locally deleted; it has been remotely deleted from 'origin'
- You are now on branch 'develop'

### Riferimenti

- [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/). 
- [Quick guide](https://danielkummer.github.io/git-flow-cheatsheet/). 
- [Tutorial](https://it.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). 

## Link utili
- [The most useful git commands](https://orga.cat/posts/most-useful-git-commands)