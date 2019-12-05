Come abbiamo visto nella scorsa esercitazione([CLICCA QUI](https://github.com/NoemiOssola/chatUDP) ) esistono due protocolli di rete: l' UDP e il **TCP**.

***

# IL TCP

![1](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4DE0bRyljqo49r8FnS5AaNcrzKYyuWdmGpKHtpfI0cWXJtSuH&s)

Il TCP(_Transmission Control Protocol_) è un protocollo di rete a pacchetto di livello di trasporto, appartenente alla suite di protocolli Internet, che si occupa di controllo della trasmissione ovvero rendere affidabile la comunicazione dati in rete tra mittente e destinatario.


Esso offre un servizio di trasporto a circuito virtuale, gestisce le eventuali ritrasmissioni delle unità non ricevute, ed effettua il riordino dei pacchetti fuori sequenza. 


Nel TCP, esiste una fase precedente alla comunicazione vera e propria, mediante la quale su entrambi gli estremi vengono predisposti dei buffer, e viene inizializzata una informazione di stato presso i due terminali, che tiene traccia dei pacchetti inviati e ricevuti.

## **CARATTERISTICHE PRINCIPALI:**

TCP è un protocollo orientato alla connessione, ovvero prima di poter trasmettere dati deve stabilire la comunicazione, negoziando una connessione tra mittente e destinatario, che rimane attiva anche in assenza di scambio di dati e viene esplicitamente chiusa quando non più necessaria. Esso quindi possiede le funzionalità per creare, mantenere e chiudere una connessione.
TCP è un protocollo affidabile: garantisce la consegna dei segmenti a destinazione attraverso il meccanismo degli acknowledgements.
Il servizio offerto da TCP è il trasporto di un flusso di byte bidirezionale tra due applicazioni in esecuzione su host differenti. Il protocollo permette alle due applicazioni di trasmettere contemporaneamente nelle due direzioni, quindi il servizio può essere considerato "Full-duplex" anche se non tutti i protocolli applicativi basati su TCP utilizzano questa possibilità.
Il flusso di byte prodotto dall'applicazione (o applicativo, o protocollo applicativo) sull'host mittente, viene preso in carico da TCP per la trasmissione, viene quindi frazionato in blocchi, detti segmenti, e consegnato al TCP sull'host destinatario che lo passerà all'applicativo indicato dal numero di porta del destinatario nell'header del segmento (es.: applicativo HTTP, porta 80).
TCP garantisce che i dati trasmessi, se giungono a destinazione, lo facciano in ordine e una volta sola ("at most once"). Più formalmente, il protocollo fornisce ai livelli superiori un servizio equivalente ad una connessione fisica diretta che trasporta un flusso di byte. Questo è realizzato attraverso vari meccanismi di acknowledgment e di ritrasmissione su timeout.
TCP offre funzionalità di controllo di errore sui pacchetti pervenuti grazie al campo checksum contenuto nella sua PDU.
TCP possiede funzionalità di controllo di flusso tra terminali in comunicazione e controllo della congestione sulla connessione, attraverso il meccanismo della finestra scorrevole. Questo permette di ottimizzare l'utilizzo dei buffer di ricezione/invio sui due end devices (controllo di flusso) e di diminuire il numero di segmenti inviati in caso di congestione della rete.
TCP fornisce un servizio di multiplazione delle connessioni su un host, attraverso il meccanismo dei numeri di porta del mittente.








![2](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/TCP-Chiusura-a-4-vie.png/640px-TCP-Chiusura-a-4-vie.png)

