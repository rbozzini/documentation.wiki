# Indice

- [Riferimenti](##riferimenti)
  * [Le basi](#le-basi)
  * [Serie su Medium](#serie-su-medium)
- [Comandi utili](#comandi-utili)
- [Quick build & run (docker file)](#quick-build--run-docker-file)
- [Pubblicare un'immagine](pubblicare-unimmagine)
- [Dockerfile](dockerfile)
  * [Istruzioni Dockerfile](#istruzioni-dockerfile)

# Riferimenti

## Le basi

- [Install docker](https://www.docker.com/products/docker-desktop)
- [Tutorial](https://docs.docker.com/get-started/)

## Serie su Medium

- [Learn Enough Docker to be Useful - Part 1: The Conceptual Landscape](https://towardsdatascience.com/learn-enough-docker-to-be-useful-b7ba70caeb4b)
- [Learn Enough Docker to be Useful - Part 2: A Delicious Dozen Docker Terms You Need to Know](https://towardsdatascience.com/learn-enough-docker-to-be-useful-1c40ea269fa8)
- [Learn Enough Docker to be Useful - Part 3: A Dozen Dandy Dockerfile Instructions](https://towardsdatascience.com/learn-enough-docker-to-be-useful-b0b44222eef5)
- [Learn Enough Docker to be Useful - Part 4: Slimming Down Your Docker Images](https://towardsdatascience.com/slimming-down-your-docker-images-275f0ca9337e)


# Comandi utili

| cmd | descr |
| --- | --- |
| `docker -- version` | Versione di docker installata. |
| `docker info` | Informazioni più dettagliate sulla versione di docker installata. |
| `docker run hello-world` | Test versione di docker installata. |
| `docker image ls` | Elenco immagini installate. |
| `docker container ls`<br>`docker container ls --all`<br>`docker container ls -aq` | List Docker containers (running, all, all in quiet mode) |
| `docker build -t friendlyhello .` |  Create image using this directory's dockerfile |
| `docker run -p 4000:80 friendlyhello` |  Run "friendlyhello" mapping port 4000 to 80 |
| `docker run -d -p 4000:80 friendlyhello` |  Same thing, but in detached mode |
| `docker container ls` |  List all running containers |
| `docker container ls -a` |  List all containers, even those not running |
| `docker container stop <hash>` |  Gracefully stop the specified container |
| `docker container kill <hash>` |  Force shutdown of the specified container |
| `docker container rm <hash>` |  Remove specified container from this machine |
| `docker container rm $(docker container ls -a -q)` |  Remove all containers |
| `docker image ls -a` |  List all images on this machine |
| `docker image rm <image id>` |  Remove specified image from this machine |
| `docker image rm $(docker image ls -a -q)` |  Remove all images from this machine |
| `docker login` |  Log in this CLI session using your docker credentials |
| `docker tag <image> username/repository:tag` |  Tag <image> for upload to registry |
| `docker push username/repository:tag` |  Upload tagged image to registry |
| `docker run username/repository:tag` |  Run image from a registry |



# Quick build & run (docker file)

La cartella `doodle/cheers2019` contiene I sorgenti dell'immagine. Eseguo la build per creare l'immagine a partire dai sorgenti:

    docker build -t bozzini/cheers2019 .

`bozzini/cheers2019` è il nome che voglio attribuire al processo, . è la locazione del container.

Posso verificare la creazione dell'immagine chiedendo a docker la lista delle immagini disponibili con `docker image ls`.

Per eseguire l'applicazione contenuta nel container:

    docker run -it --rm bozzini/cheers2019

Con `docker ps` posso verificare la presenza del processo.

-p consente di mappare le porte:

    docker run -p 4000:80 friendlyhello

Qui la porta esposta del container viene mappata nella porta 4000 esternamente al container.

Per eseguire il container in background detached mode:

    docker run -d -p 4000:80 friendlyhello

Con docker container ls (o docker ps) visualizzo i processi attivi:

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                  NAMES
04a18bc7792d        friendlyhello       "python app.py"     21 seconds ago      Up 20 seconds       0.0.0.0:4000->80/tcp   clever_gauss
```

Utilizzando il `CONTAINER ID` visualizzato con docker ps posso fermare il container:

    docker container stop 04a18bc7792d

# Pubblicare un'immagine

Prima di pubblicare un'immagine è necessario targarla:

    docker tag image username/repository:tag

Esempio:

    docker tag friendlyhello bozzini/get-started:part2

Per pubblicare l'immagine:

    docker push username/repository:tag

Per eseguire l'immagine dal repository remoto:

    docker run -p 4000:80 username/repository:tag

# Dockerfile

Permette di progettare il contenuto di un container. Nel Dockerfile vengono inserite le istruzioni necessario per eseguire la build dell'immagine che verrà utilizzata per creare il container. 

Recall that a container is built from a series of layers. Each layer is read only, except the final container layer that sits on top of the others. The Dockerfile tells Docker which layers to add and in which order to add them

## Istruzioni Dockerfile

| cmd | descr |
| --- | --- |
| `FROM` | specifies the base (parent) image. |
| `LABEL` |provides metadata. Good place to include maintainer info. |
| `ENV` | sets a persistent environment variable. |
| `RUN` | runs a command and creates an image layer. Used to install packages into containers. |
| `COPY` | copies files and directories to the container. |
| `ADD` | copies files and directories to the container. Can upack local .tar files. |
| `CMD` | provides a command and arguments for an executing container. Parameters can be overridden. There can be only one CMD. |
| `WORKDIR` | sets the working directory for the instructions that follow. |
| `ARG` | defines a variable to pass to Docker at build-time. |
| `ENTRYPOINT` | provides command and arguments for an executing container. Arguments persist.  |
| `EXPOSE` | exposes a port. |
| `VOLUME` | creates a directory mount point to access and store persistent data. |