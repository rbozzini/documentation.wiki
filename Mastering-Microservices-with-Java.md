# Link sui Microservices

[Understanding Microservices: From Idea To Starting Line](https://medium.com/free-code-camp/microservices-from-idea-to-starting-line-ae5317a6ff02)
[Monolithic vs. Microservices Architecture](https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59)

# Architettura monolitica

## Vantaggi di una architettura monolitica:

* Semplice da sviluppare.
* Semplice da testare.
* Semplice da deployare. E' sufficiente copiare il pacchetto sul server.
* Facilmente scalabile orizontalmente lanciando diverse istanze del server dietro un bilanciatore.

## Svantaggi di una architettura monolitica:

* Questo approccio così semplice può comportare limitazioni per ciò che concerne la dimensione e la complessità.
* L'applicazione risulta troppo vasta e complessa per comprenderla nella sua totalità e intervenire con modifiche veloci e corrette.
* La dimensione dell'applicazione rende lo start up molto impegnativo e lungo. 
* Ogni modifica comporta il deploy dell'intera applicazione.
* L'impatto di ogni modifica al sistema non è completamente nota e comporta un notevole costo in termini di test di non regressione.
* La continuous deployment è difficilmente applicabile in un contesto così vasto.
* Sono applicazioni poco robuste. Un problema in uno qualunque dei moduli (ad esempio un memory leak) può potenzialmente causare il blocco dell'intera applicazione. 
* E' molto difficile in un contesto monolitico introdurre nuove tecnologie. Adottare un nuovo framework o un nuovo linguaggio ha un impatto sull'intera applicazione e sarà quindi molto costoso in termini di tempo e costi.

# Architettura a microservizi

L'idea alla base è suddividere l'applicazione in tante sottoparti, dette microservizi. **Ogni microservizio è una piccola applicazione strutturata in tutti i livelli logici necessari**. Alcuni possono esporre servizi REST, altri interfacce web. 

**Ogni microservizio gestisce un proprio database**. Questo può comportare la duplicazione di alcuni dati. D'altra parte questo gestione della persistenza comporta che ogni microservizio può utilizzare il tipo di database più adatto alle esigenze del servizio stesso (_polyglot persistence architecture_).

**API Gateway** - strato che coordina l'accesso alle API dell'insieme dei microservizi. Provvede a bilanciamento, caching, controllo dell'accesso e monitoraggio.



