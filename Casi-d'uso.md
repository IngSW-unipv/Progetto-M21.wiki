
# UC0: Caso d'uso di successo

Portata: Punto di ritiro

Livello: Obiettivo cliente

Attore primario: Cliente

Parti interessate:

* Cliente: vuole ritirare il suo prodotto dal punto di ritiro scelto, il prima possibile, inserendo un codice di ritiro.

* Corriere: desidera essere notificato del ritiro avvenuto o non avvenuto. 

* Hub: desidera sapere lo stato degli slot (vuoti/pieno).



Precondizione: 

* Il cliente deve essere registrato alla piattaforma.

* Il cliente ordina online e riceve un codice di tracciamento dall'azienda in cui effettua l'acquisto.

Scenario principale: 

1. Al momento del deposito dell’ordine, il cliente viene notificato tramite e-mail e riceve il codice di ritiro.

1. Il cliente si reca al punto di ritiro e inserisce il codice. 

1. Il cliente ritira il/i prodotto/i.

Garanzia di successo: Nell'area riservata lo stato dell'ordine deve essere "ritirato". 

L'utente sarà in grado di visualizzare all'interno della propria area riservata i dettagli dell'ordine archiviato.  

Estensioni:   

1. Il cliente non ritira il prodotto entro x giorni.

Varianti tecnologiche dei dati: Le notifiche verranno inviate via email.

Frequenza di ripetizione: Ogni volta che il cliente deve ritirare un consegna. 

# UC1: registrazione utente
L’utente si registra al servizio attraverso un form e in seguito potrà procedere con l’utilizzo della piattaforma. I dati necessari per la registrazione sono indirizzo e-mail e password

# UC2: accesso ai dettagli di consegna
L’utente accede all’area riservata inserendo e-mail e password. Dall’area riservata l’utente visualizza i dettagli di consegna e lo storico.

# UC3: consegna corriere 
Il corriere riceve dall’hub i pacchi da consegnare e il corrispondente numero di slot. Si reca al locker e deposita i pacchi nei corrispondenti slot. A seguito del ritiro da parte del cliente il corriere viene notificato di avvenuto ritiro.

# UC4: ritiro corriere
Nel caso di mancato ritiro da parte del cliente, il corriere riceve una notifica e si reca al locker per ritirare i pacchi non consegnati e riportarli all'hub.

# UC5: accesso amministratore
L'amministratore può 
1. Visualizzare lo stato dei locker e delle consegne
2. Accedere alle informazioni dei clienti e dei corrieri.





