### Diagramma delle classi UMl


![](https://github.com/IngSW-unipv/Progetto-M21/blob/main/images/DiagrammaClassi.jpg)

### Documentazione di Progetto

Il progetto è un'**applicazione web ** basata sul framework **Spring Boot**.

Per gestire la parte di persistenza dei dati abbiamo utilizzato il framework **JPA**, mentre abbiamo utilizzato il framework ORM **Hibernates** per automatizzare la corrispondenza tra classi e tabelle.

Il progetto presenta un **modello** che viene mappato all'interno del database, inserendo relazioni tra le tabelle secondo lo schema riportato nella sezione Model dell'UML.

L'interfacciamento con ogni tabella del **database** avviene tramite delle interfacce [NomeClasse]repo.java che estende l'interfaccia **JpaRepository** per poter accedere alle funzionalità delle **Query JPA** (è stato creato un metodo per ogni Query utilizzata)
In molti casi saranno presenti solo la firma del metodo e in base al base al nome, il framework interpreterà il metodo come una query e restituirà un singolo oggetto oppure una collection.
Il DBMS è **MySql**. Attualmente è configurato per un'istanza locale, ma è possibile modificare il database inserendo i relativi dati di accesso nel file di configurazione application.properties. Il driver utilizzato è **JDBC**.

Le classi [NomeClasse]Service.java sono le classi che gestiscono le interfacce "Repo": queste classi sono quelle che richiamano i metodi che eseguono le Query e che **aggiornano il database**.
All'interno di queste classi sono presenti inoltre metodi per la logica che si applica alle classi modello a cui corrispondono.
Per poter accedere alle classi repo, viene utilizzato il tag @Autowired che risolve ed effettua un injection di beans.

Le classi **"Service"** a loro volta vengono richiamate dalle classi [NomeClasse]Controller.java che permettono l'interfacciamento con il Model.
All'interno di queste classi vengono gestite le **richieste HTTP** alle pagine, sempre tramite annotazioni Spring Boot (@GetMapping([indirizzo pagina])).
Quando viene richiamata la relativa pagina, viene eseguito il metodo associato alla richieste GET e POST, che effettuerà le operazioni quali la visualizzazione della pagina HTML, il passaggio degli attributi o l'inserimento di dati sul DB.

Le pagine HTML sono **pagine dinamiche** che utilizzano il template engine **Thymeleaf** per creare pagine dinamiche.
Queste pagine inoltre presentano dei form o pulsanti che effettuano richieste di tipo POST che verranno a loro volta gestite dalle classi Controller.
Inoltre per la parte di Front-End è stato utilizzato **Bootstrap** per accedere ad asset e funzionalità moderne.

All'interno del progetto è stata inoltre inserita una classe **ScheduledTask**, che tramite dei tag permette di eseguire dei metodi ad intervalli di tempo definti, per esempio il metodo che gestisce l'assegnamento degli ordini presenti nell'HUB ad un courier secondo la disponibilità.
E' stata inoltre inserita una classe WebSecurityConfig.java che estende l'interfaccia WebSecurityConfigurerAdapter (componente di **Spring Security**) che permette di gestire delle permission sulle pagine e quindi avere una login page con accessi differenti in base ai ruoli. Inoltre permette di mantenere l'accesso tramite token di sessione in modo automatico.

### Entity–Relationship Model 
![](https://github.com/IngSW-unipv/Progetto-M21/blob/main/images/ER-model.png)