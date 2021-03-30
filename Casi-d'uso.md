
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

# UC1: registrazione utente
L’utente si registra al servizio attraverso un form e in seguito potrà procedere con l’utilizzo della piattaforma. I dati necessari per la registrazione sono indirizzo e-mail e password

# UC2: accesso ai dettagli di consegna
L’utente accede all’area riservata inserendo e-mail e password. Dall’area riservata l’utente accede ai dettagli di consegna e allo storico.
Se l’utente non è registrato potrà comunque visualizzare l’ordine, inserendo il codice di spedizione fornito dall’azienda in cui acquista un bene.



