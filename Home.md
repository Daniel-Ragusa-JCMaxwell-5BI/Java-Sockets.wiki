## **Linguaggio di programmazione e programma** <br>
Il linguaggio utilizzato è il Java conforme all’IDE NetBeans v8.0.2.
Il programma punta a ad inviare linee di testo da un programma, che diventa quindi il client, ad un altro, che diventa quindi il server, anche remoto.
Si utilizzano i sockets per permettere la comunicazione ed i threads per gestire il tutto.
<br>
<hr>

## **Suddivisione dei file** 
La cartella principale “Java-Sockets-master” è così suddivisa: <br>

1) <u>**Server**</u>: <br>
>      1. ServerTestoMultiThread.java 
>      2. socketWorker.java 

2) <u>**Client**</u>: <br>
>      1. ClientTest.java
>      2. Listener.java 

S.1 ServerTestoMultiThreaded.java è il file contenente il codice utilizzato per il server, quest’ultimo attende, controlla e gestisce le richieste di connessioni dei vari clients, gestendoli contemporaneamente tramite la generazione di un socket “worker” a connessione.

S.2 socketWorker.java gestisce la connessione al socket da parte di un client, esso manipola ed elabora il testo ricevuto.

C.1  ClientTesto.java contiene le righe di programmazione che permettono di connettersi al ServerTestoMultiThreaded.java sfruttando i sockets.
Sempre questo programma si occupa di inviare il testo tramite linea di comando ed utilizza un thread per ricevere i messaggi dal server.

C.2  Listener.java è un file contenente la classe runnable, questa permette di agire sul client alla ricezione del testo da parte del server
<br>
<hr>
## **Scelte di programmazione** <br>

...Work in progress...





**_Credits to_** <br>
_Jianu Alina_ <br>
_Ragusa Daniel_ <br>
_Stropiana Alessandro_
