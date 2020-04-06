# CHAT TCP
Il progetto (chatTCP) permette a più client, collegati ad un unico server, di comunicare tra loro; simulando una chat. La chat permette l'invio e la ricezione di più messaggi da più utenti. Il server deve gestire i client che si collegano e inviare a quest'ultimi i messaggi che lui stesso riceve da un solo utente. Invece il client deve rimanere sempre in ascolto, anche se non invia nulla, perché attraverso il server può ricevere messaggi da altri client.

## DIFFERENZA CON UDP
TCP e UDP sono due protocolli utilizzati per l'invio di dati. Il più affidabile è il TCP, che garantisce una completa sicurezza. Il protocollo TCP verifica sempre che il destinatario abbia ricevuto i "dati" mentre l'UDP, al contrario, non controlla pienamente gli errori ma è rispettivamente più veloce nella comunicazione. Inoltre TCP è un protocollo orientato alla connessione, ovvero prima di poter trasmettere dati deve stabilire la comunicazione tra mittente e destinatario, che rimane attiva anche in assenza di scambio di dati e viene chiusa quando non più necessaria. Al contrario UDP si occupa solo di inviare datagrammi (DatagramPacket); è senza connessione.

### SERVER
Il progetto serverTCP è composto da 3 classi: serverTCP, MessageManager e socketWorker

La classe MessageManager salva l'ultimo messaggio ricevuto e lo invia a tutti i socketWorkers che lo inviano a loro volta a tutti i Client attraverso:
> synchronized void sendNewMessaggio(String m) { //aggiorna l'ultimo messaggio nella variabile dell'oggetto this.messaggio = m; //chiedi ad ogni worker di inviare il messaggio ricevuto for (SocketWorker worker: this.workers) { worker.sendMessaggio(this.messaggio); }
La classe socketWorker rappresenta il "Lavoratore" di ogni client e gestisce la connessione tra il Client e il server, in questa classe vengono usati i Thread.

   