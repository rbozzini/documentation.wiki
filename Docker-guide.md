## Riferimenti

- [Install docker](https://www.docker.com/products/docker-desktop)
- [Tutorial](https://docs.docker.com/get-started/)

- [Learn Enough Docker to be Useful - Part 1: The Conceptual Landscape](https://towardsdatascience.com/learn-enough-docker-to-be-useful-b7ba70caeb4b)
- [Learn Enough Docker to be Useful - Part 2: A Delicious Dozen Docker Terms You Need to Know](https://towardsdatascience.com/learn-enough-docker-to-be-useful-1c40ea269fa8)


# Build e run

La cartella doodle/cheers2019 contiene una applicazione dockerizzata. Eseguo la build per...

    docker build -t bozzini/cheers2019 .

bozzini/cheers2019 è il nome che voglio attribuire al processo, . è la locazione del container.

Per eseguire l'applicazione contenuta nel container:

    docker run -it --rm bozzini/cheers2019

Con `docker ps` posso verificare la presenza del processo.