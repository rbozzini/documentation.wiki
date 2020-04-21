## Procedure Document
Learn DevOps: Jenkins - Procedure document
Practical details
Github repository: https://github.com/wardviaene/jenkins-course

Facebook group: https://www.facebook.com/groups/840062592768074/

DigitalOcean free $10 coupon: https://m.do.co/c/007f99ffb902

DigitalOcean Installation Procedure
This is just a summary, for the demo, see lecture 5: Demo - Jenkins Installation

Summary
Create DigitalOcean account

Create Droplet

Jenkins install

Configuration until you hit main screen

 

Full list of installation parameters: see https://hub.docker.com/_/jenkins/

Create DigitalOcean Account
Sign-up using https://m.do.co/c/007f99ffb902 to get $10 in credit to use on a droplet

Create droplet
with the $10 credits you can run a 1 GB memory droplet for 1 month, a 2 GB for at least 2 weeks and a 4 GB droplet for at least 1 week. The 4 GB memory droplet is recommended

Choose for ubuntu 16.04.x (xenial)

You can choose another system, but the instructions provided to install docker will only work on ubuntu xenial

Install Docker
$ sudo apt-get update

$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

 

$ sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'

$ sudo apt-get update

$ sudo apt-get install -y docker-engine

$ sudo systemctl enable docker

 

Install Jenkins
$ sudo mkdir -p /var/jenkins_home

$ sudo chown -R 1000:1000 /var/jenkins_home/

$ docker run -p 8080:8080 -p 50000:50000 -v /var/jenkins_home:/var/jenkins_home --name jenkins -d jenkins/jenkins:lts

 

Open browser and go to: http://IP:8080/ (change IP to your droplet IP)

You will be asked for initial password for the Jenkins, you can get this password by entering following command on your server.

 

$ cat /var/jenkins_home/secrets/initialAdminPassword


A screen with “Create First admin User prompt” will appear. You will need to enter a username, password, full name and email address.

Alternative Installation methods
Using a Vagrant box: https://github.com/wardviaene/devops-box

Works on Mac / Linux / Windows

Download virtualbox at www.virtualbox.org

Download vagrant at www.vagrantup.com

Download the repository, open a cmd/shell/terminal

cd into the project directory

Type “vagrant up”

Without tools, just a plain install on your Linux / Mac / Windows machine:

Download the package from https://jenkins.io/download/ and follow the instructions for your operating system

## Build nodejs app with Docker

Docker file che permette la costruzione di una immagine docker a partire dall'immagine Jenkins con l'aggiunta di docker stesso (questo perché vogliamo che Jenkins, contenuto in un container docker, possa a sua volta utilizzare docker):

```
FROM jenkins/jenkins:lts
USER root

RUN mkdir -p /tmp/download && \
 curl -L https://download.docker.com/linux/static/stable/x86_64/docker-18.03.1-ce.tgz | tar -xz -C /tmp/download && \
 rm -rf /tmp/download/docker/dockerd && \
 mv /tmp/download/docker/docker* /usr/local/bin/ && \
 rm -rf /tmp/download && \
 groupadd -g 999 docker && \
 usermod -aG staff,docker jenkins

USER jenkins
```
Eseguo la build di questa immagine docker:

`docker build -t jenkins-docker .`

> jenkins-docker è il nome che vogliamo dare a questa immagine.

Run dell'immagine:

```
docker run -p 8080:8080 -p 50000:50000 -v /var/jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock --name jenkins -d jenkins-docker
```

`/var/run/docker.sock` > permette di esporre la socket per agganciarsi a docker internamente al nostro container docker.

> In caso vi siano problemi di access denied sulla cartella sock lanciare `sudo chmod 666 /var/run/docker.sock` 

Per aprire una shell interna al container jenkins-docker:

`docker exec -it jenkins bash`

> Lanciando docker ps da dentro ho lo stesso risultato che vedo da fuori.

Nel job jenkins ho configurato la sezione **Docker build and publish** in modo che pubblichi in Docker hub l'immagine della applicazione nodejs su [docker hub](https://hub.docker.com/repository/docker/bozzini/docker-nodejs-demo/tags?page=1). Vanno inserite le credenziali in *Registry credentials*. Il job pubblica quindi l'immagine in Docker hub. Da qui la possiamo scaricare e lanciare.

Per scaricare e lanciare l'immagine dal Docker hub:

```
docker pull bozzini/docker-nodejs-demo

docker run -p 3000:3000 -d --name my-nodejs-app bozzini/docker-nodejs-demo
```

- `my-nodejs-app` > nome del container docker che sto lanciando
- `bozzini/docker-nodejs-demo` > nome dell'immagine docker da cui lancio il container

Posso verificare il funzionamento della mia app con un curl:

`curl localhost:3000`

O direttamente da browser.

## Jenkins job DLS

Rivedere la lezione 17 mettendo i file groovy in un mio repository, quindi modificare il job seed.