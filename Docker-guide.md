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
- [Learn Enough Docker to be Useful - Part 5: 15 Docker Commands You Should Know](https://towardsdatascience.com/15-docker-commands-you-should-know-970ea5203421)
- [Learn Enough Docker to be Useful - Part 6: Pump up the Volumes: Data in Docker](https://towardsdatascience.com/pump-up-the-volumes-data-in-docker-a21950a8cd8)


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

Un container è costruito su una serie di layer. Tutti i layer sono readonly ad eccezione del container finale situato in cima alla stratificazione. Dockerfile fornisce le istruzioni necessarie per costruire la pila di layer.

Una istruzione nel Dockerfile è costituita da un comando a lettere maiuscole seguito dagli argomenti. 

Le uniche istruzioni in grado di creare layer sono `FROM`, `RUN`, `COPY`, e `ADD`.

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


    FROM ubuntu:18.04

Richiede di utilizzare una precisa immagine di base, detta anche immagine _parent_. ubuntu è il nome di un Docker repository che fornisce immagini del sistema operativo Ubuntu, mentre il tag 18.04 individua la versione da scaricare.

```
FROM python:3.7.2-alpine3.8
LABEL maintainer="jeffmshale@gmail.com"
ENV ADMIN="jeff"
RUN apk update && apk upgrade && apk add bash
COPY . ./app
ADD https://raw.githubusercontent.com/discdiver/pachy-vid/master/sample_vids/vid1.mp4 \
/my_app_directory
RUN ["mkdir", "/a_directory"]
CMD ["python", "./my_script.py"]
```

`RUN` è utilizzata per installare pacchetti all'interno dell'immagine. Nell'esempio, `apk update && apk upgrade` eseguono l'update dei pacchetti dall'immagine parent. `&& apk add bash` richiede l'installazione di _bash_.

`RUN` può utilizzare una sintassi `JSON` array per specificare comandi da lanciare. Ad esempio `RUN ["mkdir", "/a_directory"]` crea una directory.

`COPY` permette di copiare file e cartelle dalla directory di build in una cartella nel container. `COPY . ./app` copia il contenuto della cartella di build all'interno della cartella `app` del container. Se la cartella nel container non esiste viene creata.

`ADD` è equivalente a `COPY` e in più:
- Permette di copiare file da una locazione remota all'interno del container
- Permette di estrarre archivi TAR.

`CMD` fornisce a Docker un comando da eseguire quanto è partito. Non viene eseguito quindi in fase di build. E' possibile specificare un solo comando CMD in un Dockerfile.

```
FROM python:3.7.2-alpine3.8
LABEL maintainer="jeffmshale@gmail.com"
# Install dependencies
RUN apk add --update git
# Set current working directory
WORKDIR /usr/src/my_app_directory
# Copy code from your local context to the image working directory
COPY . .
# Set default value for a variable
ARG my_var=my_default_value
# Set code to run at container run time
ENTRYPOINT ["python", "./app/my_script.py", "my_var"]
# Expose our port to the world
EXPOSE 8000
# Create a volume for data storage
VOLUME /my_volume
```