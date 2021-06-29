# UC0: Caso d'uso di successo

Portata: Punto di ritiro

Livello: Obiettivo customer

Attore primario: Customer

Parti interessate:
* Customer: vuole ritirare il suo prodotto dal punto di ritiro scelto, il prima possibile, inserendo un pickup code.
* Courier: desidera essere notificato del ritiro avvenuto o non avvenuto.
* Admin: desidera sapere lo stato degli slot (vuoti/pieno).


Precondizione: 

* Il customer deve essere registrato alla piattaforma.

* Il customer ordina online e riceve un tracking code dall'azienda in cui effettua l'acquisto.

Scenario principale: 

1. Al momento del deposito dell’ordine, il customer viene notificato tramite notifica pop-up e riceve il pickup code.

1. Il customer si reca al punto di ritiro virtuale ed inserisce il pickup code.

1. Il customer ritira il/i prodotto/i.


Garanzia di successo: Nell'area riservata lo stato dell'ordine deve essere "withdrawn". 

L'utente sarà in grado di visualizzare all'interno della propria area riservata i dettagli di tutti gli ordini.  

Estensioni:   

1. Il cliente non ritira il prodotto entro 2 giorni.

Varianti tecnologiche dei dati: Le notifiche verranno inviate via pop-up.

Frequenza di ripetizione: Ogni volta che il cliente deve ritirare un consegna. 

# UC1: registrazione utente
Il customer si registra al servizio attraverso un form e in seguito potrà procedere con l’utilizzo della piattaforma. I dati necessari per la registrazione sono nome e cognome, indirizzo e-mail e password

# UC2: accesso ai dettagli di consegna
L’utente accede all’area riservata inserendo e-mail e password. Dall’area riservata l’utente visualizza i dettagli di consegna e lo storico.

# UC3: consegna courier
Il courier riceve dall’hub i pacchi da consegnare. Tramite l’interfaccia deposita i pacchi nei corrispondenti slot. A seguito del ritiro da parte del customer il courier viene notificato di avvenuto ritiro.

# UC4: corriere rimanda indietro l'ordine
Nel caso di mancato ritiro da parte del customer, il courier riceve una notifica e tramite interfaccia ritira i pacchi non consegnati per riportarli all'hub.