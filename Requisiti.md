# 1. Requisiti funzionali:
Il sistema deve permettere:
* L'autenticazione dei customers (registrazione e login);
* L'assegnazione delle consegne al relativo slot, in base a criteri dimensionali;
* La generazione e invio del codice di ritiro al customer;
* L'invio delle notifiche al courier, per avvenuto o mancato ritiro;
* L'invio delle notifiche al customer, per avvenuta consegna;
* Al courier di consegnare e ritirare pacchi dopo identificazione (login);
* Al customer di ritirare le proprie consegne tramite un codice di ritiro;
* All'amministratore di accedere e gestire gli utenti di ogni tipo, aggiungere ed eliminare utenti, visualizzare lo storico di tutti gli ordini.



# 2. Requisiti non funzionali:
2.1 Requisiti di prodotto:
* Interfaccia customer, courier, amministratore.
* Accesso tramite browser

2.2 Requisiti organizzativi:
* Linguaggi: Java 11, HTML, CSS, Javascript
* Tools: maven, Json Reader, Hibernate
* Framework: Spring Boot, Spring Security, JUnit 5, Mockito, JPA
* Librerie: JDBC, Bootstrap, thymeleaf
* Database: MySQL

2.3 Requisiti esterni:
* Interoperabilità con altri sistemi: il programma riceve dettagli degli ordini da aziende affiliate (processo simulato tramite l’inserimento degli ordini dalla pagina dell’admin tramite file json).

