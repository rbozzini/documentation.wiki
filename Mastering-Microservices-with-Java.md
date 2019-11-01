# Link sui Microservices

- [Understanding Microservices: From Idea To Starting Line](https://medium.com/free-code-camp/microservices-from-idea-to-starting-line-ae5317a6ff02)
- [Monolithic vs. Microservices Architecture](https://articles.microservices.com/monolithic-vs-microservices-architecture-5c4848858f59)
- [Design Driven Development](https://blog.prototypr.io/design-driven-development-36a30dd8088c)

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

## Vantaggi di una architettura a microservizi

- La complessità è suddivisa in piccole applicazioni più veloci da deplorare e più semplici da comprendere e mantenere.
- Ogni servizio può essere in carico ad un team che lo sviluppa ed è completamente focalizzato su quel servizio.
- Più semplice adottare nuove tecnologie.
- Ogni microservizio può essere deplorato in modo autonomo rendendo così possibile la continuous deployment.

## Svantaggi di una architettura a microservizi

- Necessario gestire un sistema distribuito: implementare uno strato di comunicazione ed interconnessione e gestire il fallimento di un modulo.
- La distribuzione del database può essere critica qualora una operazione comporti modifiche in differenti servizi e queste modifiche devono avvenire in transazione.
- Test più complesso perché è necessario per testare un microservizio che siano disponibili anche tutti i servizi che a questo sono interconnessi.
- Modifiche che comportano interventi in diversi servizi sono più critiche perché comportano una attenta analisi e coordinazione.
- Il deploy è più complesso: ogni microservizio deve essere configurato, deplorato e monitorato.



