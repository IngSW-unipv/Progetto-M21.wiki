
# Descrizione dei test
I casi di test si concentrano sulla classe HubService.
* FUNZIONE DELIVER
> * controlla che lo stato di consegna dell’ordine sia correttamente assegnato come Delivered.
> * controlla che la data di consegna sia quella attuale.
* FUNZIONE WITHDRAW
> * controlla che lo stato di consegna dell’ordine sia correttamente assegnato come Withdrawn.
> * controlla che l’eccezione sia correttamente lanciata in caso orderDetails sia null. Questo può succedere inserendo il pickup code sbagliato.
* FUNZIONE SENDBACKTOHUB
> * controlla che la data di consegna sia null. Questo è sensato in quanto ad un pacco non ritirato viene annullato sia lo stato di consegnato che la rispettiva data.
> * controlla che lo stato di consegna sia Hub.
* FUNZIONE ADDORDERTOPROFILE
> * controlla che l’user sia assegnato correttamente all’ordine aggiunto.
> * controlla che l’eccezione sia correttamente lanciata in caso orderDetails sia null. Questo può succedere inserendo il tracking code sbagliato.
