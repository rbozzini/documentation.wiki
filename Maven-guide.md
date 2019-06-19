# Maven

## Comandi

Build del progetto:

    mvn compile

Creazione jar:

    mvn package

Crea la cartella `<my-project>/target` contenente il Jar che ha prodotto. Per lanciare l'applicazione:

    java -cp <nome-jar>.jar <main-class>

Per eliminare la cartella `target`:

    mvn clean

Per creare una nuova build forzando l'aggiornamento, concatenare i due comandi:

    min clean package

## Plugin

[Documentazione plugin](https://maven.apache.org/plugins/index.html)