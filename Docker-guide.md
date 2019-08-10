# Indice

- [Riferimenti](##riferimenti)
  * [Le basi](#le-basi)
  * [Serie su Medium](#serie-su-medium)
- [Comandi utili](#comandi-utili)
- [Quick build & run (docker file)](#quick-build--run-docker-file)

# Riferimenti

## Le basi

- [Install docker](https://www.docker.com/products/docker-desktop)
- [Tutorial](https://docs.docker.com/get-started/)

## Serie su Medium

- [Learn Enough Docker to be Useful - Part 1: The Conceptual Landscape](https://towardsdatascience.com/learn-enough-docker-to-be-useful-b7ba70caeb4b)
- [Learn Enough Docker to be Useful - Part 2: A Delicious Dozen Docker Terms You Need to Know](https://towardsdatascience.com/learn-enough-docker-to-be-useful-1c40ea269fa8)
- [Learn Enough Docker to be Useful - Part 3: A Dozen Dandy Dockerfile Instructions](https://towardsdatascience.com/learn-enough-docker-to-be-useful-b0b44222eef5)

# Comandi utili

| cmd | descr |
| --- | --- |
| `docker -- version` | Versione di docker installata. |
| `docker info` | Informazioni più dettagliate sulla versione di docker installata. |
| `docker run hello-world` | Test versione di docker installata. |
| `docker image ls` | Elenco immagini installate. |
| `docker container ls`<br>`docker container ls --all`<br>`docker container ls -aq` | List Docker containers (running, all, all in quiet mode) |


# Quick build & run (docker file)

La cartella `doodle/cheers2019` contiene I sorgenti dell'immagine. Eseguo la build per creare l'immagine a partire dai sorgenti:

    docker build -t bozzini/cheers2019 .

`bozzini/cheers2019` è il nome che voglio attribuire al processo, . è la locazione del container.

Posso verificare la creazione dell'immagine chiedendo a docker la lista delle immagini disponibili con `docker image ls`.

Per eseguire l'applicazione contenuta nel container:

    docker run -it --rm bozzini/cheers2019

Con `docker ps` posso verificare la presenza del processo.