[Setup VB Ubuntu Server](Setup-VB-Ubuntu-Server)
[Installazione Elasticsearch e Kibana in VB Ubuntu Server](Installazione-Elasticsearch-e-Kibana-in-VB-Ubuntu Server)

## Setup VB Ubuntu Server

Download iso [Ubuntu Server](https://ubuntu.com/#download).

[Istruzioni](https://askubuntu.com/questions/775762/how-do-you-copy-paste-between-mac-osx-and-ubuntuserver-14-04-inside-virtualbox) per aprire una porta ssh in VB.

Start Ubuntu Server:

```
vboxmanage startvm "Ubuntu Server" --type headless
```

Connect ssh:

```
ssh -l rossella 127.0.0.1 -p 2222
```

Logout e uscita da ssh:

```
logout
vboxmanage controlvm "Ubuntu Server" poweroff
```

Alias comodi:

```
alias startubuntu='/Users/rossellabozzini/Corsi/UdemyElasticsearch/start-ubuntu-server.sh'
alias stopubuntu='vboxmanage controlvm "Ubuntu Server" poweroff'
```

[Istruzioni](https://sundog-education.com/elasticsearch/) per installare Elasticsearch e Kibana in Ubuntu Server.

## Installazione Elasticsearch e Kibana in VB Ubuntu Server

[Istruzioni](https://sundog-education.com/elasticsearch/)

Cartella di installazione di Elasticsearch: `/etc/elasticsearch`