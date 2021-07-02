### Architettura Software

Dal punto di vista progettuale è stata implementata una architettura “mista” che comprende quella a strati e Model-View-Controller.

***

![](https://github.com/IngSW-unipv/Progetto-M21/blob/main/images/ArchitetturaStrati.png)

**Architettura a strati:** ogni strato offre servizi al livello adiacente. Questa architettura è modellata con il pattern architetturale façade, esso si occupa di evitare l’accoppiamanto verso I singoli elementi del sottosistema nascondendo la complessità delle operazioni. 
Gli strati che compongo l’applicazione sono:
* **Presentation Layer:** interfaccia utente dell’applicazione
* **Business Layer:** gestisce tutta la logica aziendale e consiste in classi di servizio.
* **Persistence Layer:** contiene tutta la logica di archiviazione e traduce gli oggetti di business da e verso il database
* **Database Layer**: responsabile dell’iterazione con il database, vengo eseguite operazioni attraverso interfacce Jpa le cui operazioni principali sono: crea, recupera, aggiorna, elimina.

***

![](https://github.com/IngSW-unipv/Progetto-M21/blob/main/images/ArchitetturaSpring.png)

**Model-View-Controller (MVC)** si pone come obiettivo quello di minimizzare l’accoppiamento tra la gestione dei dati e la loro presentazione, separa la logica di dominio, di applicazione e di business. Per far ciò l’applicazioni viene divisa in tre parti: il modello, la vista e il controller.
* **Model:** astrae lo stato del dominio applicativo, i suoi dati e le operazioni che li manipolano. I servizi eseguono la logica di business utilizzando le classi del modello. Comunicano con interfacce JPA per iterazioni con il database creando, modificando o aggiungendo records nelle tabelle.
* **View:** gestisce la presentazione dei dati all’utente, implementato in html e thymeleaf un template engine
* **Controller:** le richieste vengono inviate al controller che ne esegue le mappature e le gestisce richiamando la logica dei servizi.





