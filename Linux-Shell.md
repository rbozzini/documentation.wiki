## awk

```
$ cat simple_data.txt 
Name	ID	Team
Scott	314	Purple
Ananti  991     Orange
Jian    3127    Purple
Miguel  671     Green
Wes	1337	Orange
Anne	556	Green
$ awk '{print $2}' simple_data.txt
ID
314
991
3127
671
1337
556
$ awk '{print $2 "\t" $1}' simple_data.txt 
ID	Name
314	Scott
991	Ananti
3127	Jian
671	Miguel
1337	Wes
556	Anne
```

Sort numerico:

```
$ awk '{print $2 "\t" $1}' simple_data.txt | sort -n
ID	Name
314	Scott
556	Anne
671	Miguel
991	Ananti
1337	Wes
3127	Jian
```

## sed

Sostituisco tutte le occorrenze di 'Orange' con 'XXX':

```
$ sed "s/Orange/XXX/" simple_data.txt 
Name	ID	Team
Scott	314	Purple
Ananti  991     XXX
Jian    3127    Purple
Miguel  671     Green
Wes	1337	XXX
Anne	556	Green
```

## Sort

```
$ cat simple_data.txt 
Name	ID	Team
Scott	314	Purple
Ananti  991     Orange
Jian    3127    Purple
Miguel  671     Green
Wes	1337	Orange
Anne	556	Green
$ sort simple_data.txt 
Ananti  991     Orange
Anne	556	Green
Jian    3127    Purple
Miguel  671     Green
Name	ID	Team
Scott	314	Purple
Wes	1337	Orange
```

Ordina alfabeticamente la seconda colonna:

```
$ sort -k2 simple_data.txt
Wes	1337	Orange
Jian    3127    Purple
Scott	314	Purple
Anne	556	Green
Miguel  671     Green
Ananti  991     Orange
Name	ID	Team
```

Ordina numericamente la seconda colonna:

```
$ sort -k2 -u simple_data.txt
Wes	1337	Orange
Jian    3127    Purple
Scott	314	Purple
Anne	556	Green
Miguel  671     Green
Ananti  991     Orange
Name	ID	Team
```

## System command

Ricerca dei file che mostrano informazioni sulla distribuzione:

```
ls -lah /etc/*release
-rw-r--r-- 1 root root 97 ott 14 16:31 /etc/lsb-release
lrwxrwxrwx 1 root root 21 nov 16 00:00 /etc/os-release -> ../usr/lib/os-release
```

Stampo le informazioni contenute in quei file:

```
$ cat /etc/*release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=19.10
DISTRIB_CODENAME=eoan
DISTRIB_DESCRIPTION="Ubuntu 19.10"
NAME="Ubuntu"
VERSION="19.10 (Eoan Ermine)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 19.10"
VERSION_ID="19.10"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=eoan
UBUNTU_CODENAME=eoan
```

Versione del Kernel:

```
$ uname -a
Linux rossella-VirtualBox 5.3.0-23-generic #25-Ubuntu SMP Tue Nov 12 09:22:33 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
```

RAM:

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:          3,8Gi       859Mi       1,1Gi        29Mi       1,9Gi       2,7Gi
Swap:         2,0Gi          0B       2,0Gi
```

CPU info:

`$ cat /proc/cpuinfo`

## Esempi di comandi

`tar -xzf log.tar.gz -O | grep "input_userauth_request" | awk '{print $9}' | sort -u`

- Estrae su standard output
- Ricerca una specifica stringa
- Estrae il nono item
- Ordina in modo univoco
