# MongoDb

## Basics

Creare cartella per il db:

    sudo mkdir -p /data/db

Dare diritti completi alla cartella `db`:

    cd /data
    chmod a+rwx

Avvio server locale su localhost:27017

    cd <mongo-root>/bin
    ./mongod

Apertura shell mongo client:

    cd <mongo-root>/bin
    ./mongo