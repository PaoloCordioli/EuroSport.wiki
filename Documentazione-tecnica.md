### RELAZIONE TECNICA PROGETTO

1. Introduzione <br>
1.1 Propositi <br>
1.2 Obiettivi <br>
1.3 Riferimenti <br>
1.4 Panoramica <br>
1. Descrizione generale <br>
2.1 Funzionalità del prodotto <br>
2.2 Caratteristiche utente <br>
2.3 Vincoli generali <br>
2.4 Assunzioni e dipendenze <br>
1. Requisiti specifici <br>
3.1 Requisiti di interfaccia esterna <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.1 Interfaccia utente <br> 
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.3 Interfaccia software <br> 
3.2 Requisiti funzionali <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Scelta campionato di calcio <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Visualizzazione partite <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br> 
3.3 Requisiti di prestazione <br> 
3.4 Vincoli di progetto

***

1. Introduzione <br>
1.1 Propositi <br>
Il proposito di questo documento è quello di specificare i requisiti della nostra applicazione “EuroSport” per facilitarne la comprensione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).

	1.2 Obiettivi <br>
	Si desidera fornire un servizio relativo ad eventi sportivi calcistici.

	1.3 Riferimenti <br>
	Come riferimenti abbiamo ricavato l’API necessario per la nostra applicazione dal sito: www.programmableweb.com/apis/directory API ricavato: football-api.com/documentation2/#!/Competitions/get_competitions

	1.4 Panoramica <br>
Il servizio che forniamo deve permettere all’utente di visualizzare in tempo reale i risultati delle partite, i marcatori e gli assist man e la classifica generale di un determinato campionato calcistico.


2.&nbsp;Descrizione generale <br>
&nbsp;&nbsp; 2.1 Funzionalità del prodotto <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; L’applicazione “EuroSport” deve: : <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - Mostrare a video i campionati di calcio in un’apposita sezione da cui l’utente potrà &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;selezionare la sua preferenza; <br>
 &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - Mostrare a video i risultati delle partite in una certa giornata; <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - Mostrare a video i marcatori e gli assit man delle diverse partite in una giornata; <br>
&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; - Mostrare a video la classifica di un certo campionato. <br>
 

&nbsp;&nbsp; 2.2 Caratteristiche utente <br>
&nbsp;&nbsp; L’utente dell’applicazione non deve avere particolari abilità in campo informatico, deve sapersi &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;muoversi all’interno di una pagina web.

&nbsp;&nbsp; 2.3 Vincoli generali <br>
&nbsp;&nbsp; Nessuno

&nbsp;&nbsp; 2.4 Assunzioni e dipendenze  
&nbsp;&nbsp; L’applicazione “EuroSport” dovrà essere utilizzata su macchine dotate di una connessione ad &nbsp;&nbsp;&nbsp;internet.

3.&nbsp;Requisiti specifici <br>
&nbsp;&nbsp; 3.1 Requisiti di interfaccia esterna <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.1 Interfaccia utente <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “EuroSport” deve essere dotata di una friendly user interface, con menu  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(intestazione da cui scegliere i campionati),tabelle, pulsanti e calendario per selezionare una &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;certa giornata. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “EuroSport” non deve interfacciarsi con nessun sistema hardware. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.1.3 Interfaccia software <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; L’applicazione “EuroSport” deve interfacciarsi con l’API per richiedere i dati necessari. <br>

&nbsp;&nbsp; 3.2 Requisiti funzionali <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1 Scelta campionato di calcio <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consente all’utente di poter scegliere un campionato fra quelli proposti. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Scelta del campionato premendo sul relativo pulsante. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Premendo sul pulsante di un campionato verrà settato in una variabile “IDcampionato” il &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;relativo ID. Verrà fatta successivamente una richiesta all’API con l’id salvato precedentemente il &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;quale si preoccuperà di restituire le informazioni della classifica delle partite del campionato &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scelto. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Come output verrà stampato a video automaticamente la classifica delle squadre presenti in &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;quel determinato campionato. La classifica è rappresentata in una tabella creata in html. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1 Visualizzazione partite <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Consente all’utente di poter visualizzare le partite di una determinata giornata di un certo &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;campionato con il relativo risultato ed eventuali marcatori ed assist man. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; La data viene ricavata da un apposito calendario creato in html. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Viene contattato l’API a cui vengono passati come parametri l’ID del campionato selezionato e &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;la data in formato gg.mm.aaa ed esso ci restituirà le partite di quella determinata giornata. <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Come output verranno stampate a video le partite di una determinata data fornita &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;precedentemente dall’utente accompagnate dalle relative informazioni quali: marcatori, assist &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;man e minuto in cui è stato segnato il gol. Nel caso la partita non sia stata ancora giocata &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;verrà mostrato a video invece che il risultato, il relativo orario di inizio. <br> 

&nbsp;&nbsp; 3.3 Requisiti di prestazione <br>
&nbsp;&nbsp; Sono richiesti tempi di risposta ragionevolmente contenuti per la stampa a video delle classifiche e 
&nbsp;&nbsp;&nbsp;delle partite.

&nbsp;&nbsp; 3.3 Vincoli di progetto <br>
&nbsp;&nbsp; Nessuno.

